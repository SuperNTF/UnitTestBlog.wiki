##单测常见问题的总结

###RACCommand测试篇

#####1、异步测试，例如command。

	XCTestExpectation *expectation = [self expectationWithDescription:@"测试command"]；
	[viewModel.command.errors subscribeNext:^(NSError * _Nullable x) {
		[expectation fulfill];
	}];
	[viewModel.command execute:nil];
	[self waitForExpectationsWithTimeout:timeOut handler:nil];
或者用dispatch_after延迟执行断言。

#####2、如何mock以下例子中的service的返回数据。
	 RACCommand *command = [[RACCommand alloc] initWithSignalBlock:^RACSignal * _Nonnull(id  _Nullable input) {
	 	return [service doSomething];
	 }];

代码如下：

	 id serviceMock = OCMClassMock([Service class]);
	 viewModel.service =  serviceMock;
	 RACSignal *signal =[RACSignal return: [[Model alloc] init]];
	 OCMStub([serviceMock dosomething]).andReturn(signal);
	

#####3、如何测试以下例子中的代码1或代码2中的逻辑。
	 RACCommand  *command = [[RACCommand alloc] initWithSignalBlock:^RACSignal * _Nonnull(id  _Nullable input) {
	  		//signalBlock
	  		return [RACSignal return:@(1)];
	    }];
	[command.executionSignals.switchToLatest subscribeNext:^(GZCAppointModel *x) {
	       //代码1
	}];
	[command.errors subscribeNext:^(NSError * _Nullable x) {
	       //代码2
	 }];
command有个私有属性signalBlock，在case中创建一个临时的block替换signalBlock，在block return的signal中修改send的信号内容。代码如下：


	typedef RACSignal<id> *(^GZNTestSignalBlock)(id input);
    GZNTestSignalBlock block = ^RACSignal*(id input){
        return [RACSignal createSignal:^RACDisposable * _Nullable(id<RACSubscriber>  _Nonnull subscriber) {
            [subscriber sendNext:data];
            [subscriber sendCompleted];
            return nil;
        }];
    };
    [viewModel.command setValue:block forKey:@"signalBlock"];

#####4、测试command的signalBlock。
command excute 是异步执行的，想要同步测试signalBlock可以获取command的signalBlock，调用signalBlock，返回值是一个signal，只要订阅这个signal，就可以触发这个signal的didSubscribe。代码如下：
 
    GZNTestSignalBlock block = [viewModel.command valueForKey:@"signalBlock"];
    RACSignal *signal = block(data);
    [signal subscribeNext:^(id  _Nullable x) {}];


###mock数据测试篇

#####1、如何mock单例
	id mockMgr = OCMClassMock([SingletonMgr class]);
	OCMStub([mockMgr sharedInstance]).andReturn(mockMgr);
	  
#####2、OCMClassMock()和OCMStrictClassMock()和OCMPartialMock()的区别，举个例子：

	ViewModel *vm = OCMClassMock([ViewModel class]);
	[vm loadData];
现象：并没有调用loadData方法。

	ViewModel *vm = OCMStrictClassMock([ViewModel class]);
	[vm loadData];
现象：抛出异常。

	ViewModel *vm = [[ViewModel alloc] init];
	id mockVM = OCMPartialMock([ViewModel class]);
	[mockVM loadData];
现象：调用真实对象的loadData方法。

总结：

* OCMClassMock方法mock出来的对象，可以引用真实对象的方法或属性，但是do nothing。
* OCMStrictClassMock方法mock出来的对象，不能引用没有被stub的方法，引用会crash！
* OCMPartialMock方法mock出来的对象，调用没有被stub的方法会走真实的方法。
	
#####3、OCMClassMock()和OCMPartialMock()分别的使用场景
OCMClassMock：在测试的代码块中，依赖其他类，并调用依赖类的某个方法。可以用OCMClassMock方法，mock一个依赖类实例，并且stub掉调用的方法。举个例子：

	//classA *aObj;
	- (void)function{
		id obj =[aObj aFunction];
		...
		return a;
	}
	//unit test
	- (void) testFunction{
		 id mock = OCMClassMock(classA);
		 OCMStub([mock aFunction]).andReturn([OCMArg any]);
	}
	
OCMPartialMock：在测试的代码块中，依赖本类的其他方法的时候，可以用OCMPartialMock方法，mock一个测试的类，并且stub掉依赖的方法。举个例子：

	//类名 Class
	- (void)function{
		id obj =[self otherFunction];
		...
		return a;
	}
	//unit test
	- (void) testFunction{
		 Class cls = [[Class alloc] init];
		 id mock = OCMPartialMock(cls);
		 OCMStub([mock otherFunction]).andReturn([OCMArg any]);
	}
	
总结：
在测试的代码段中，依赖了什么mock什么。依赖本类用OCMPartialMock，依赖其他类最好用OCMClassMock。
	
###其他
#####1、快速模拟网络返回数据

	//解析文件中的json
	- (void)handleJsonFileName:(NSString *)fileName output:(id)output
	{
	    id jsonData = [self jsonFromFileName:fileName type:@"json"];
	    [service handleResponseData:jsonData forOutObject:output];
	}
	//文件内容转json
	- (id)jsonFromFileName:(NSString *)name type:(NSString *)type
	{
	    NSBundle *bundle = [NSBundle bundleForClass:[self class]];
	    NSString *path = [bundle pathForResource:name ofType:type];
	    NSString * bodyString = [NSString stringWithContentsOfFile:path encoding:NSUTF8StringEncoding error:nil];
	    NSError *__autoreleasing *error = nil;
	    id json = [NSJSONSerialization JSONObjectWithData:[bodyString dataUsingEncoding:NSUTF8StringEncoding] options:NSJSONReadingMutableContainers error:error];
	    if (!json) {
	        NSAssert(json, @"response string is invaild json");
	    }
	    return json;
	}

举个例子：

	GZCityListResponseEntity *output = [[GZCityListResponseEntity alloc] init];
	[self handleJsonFile:@"citylist" output:output];
	

#####2、某些类在init的时候，会调用某些方法，可能会影响我们要测试的case。
场景：viewmodel在init的时候调用了func以及其他方法，func里面调用了funcA，当我们想要测试funcA的时候，为了保证测试funcA的case不受其他方法的污染，可以屏蔽viewmodel中init的func。但是OCMClassMock()和OCMPartialMock()都不能满足我们的需求。

解决思路：用category创建一个空方法，与想要跳过的方法交换，

代码如下：
	
	//构建category
	GZNMOCK_CATEGORY__INSTANCE_METHOD__NORETURN(ViewModel, testInit, testInitialize)
	//交换方法
	[viewModel swizzleMethordA:@selector(testInitialize) methordB:@selector(initialize)];
	
case结束之后，把方法交换回来，保证本次修改不会影响其他case。

#####3、快速构建category
测试某些case的时候，想要屏蔽掉某些方法可以选择用category，替换掉原来的方法。具体的使用场景，见3。代码如下：

	//category 创建空方法
	#define GZNMOCK_CATEGORY__INSTANCE_METHOD__NORETURN(__className,__categoryName,__method)               \
	\
	@interface __className (__categoryName)   \
	- (void)__method;   \
	@end \
	\
	@implementation __className (__categoryName) \
	- (void)__method {}\
	\
	@end
	
	#define GZNMOCK_CATEGORY__INSTANCE_METHOD__RETURN(__className,__categoryName,\
	__method,__returnCls,__returnValue)               \
	\
	@interface __className (__categoryName)    \
	\
	- (__returnCls)__method; \
	\
	@end \
	\
	@implementation __className (__categoryName) \
	- (__returnCls)__method \
	{ return __returnValue;}\
	\
	@end


#####4、私有方法或者属性，可以通过protocol暴露出来。举个例子：
	@protocol GZNViewModelProtocol
	@property (nonatomic, strong) id property;
	- (void)function;
	@end

#####5、查看单测覆盖率

* command+U 先跑一遍单测
* 工程文件的目录里 Pods-> XcodeCoverage
* 找到getcov文件，拖进终端 后面追加 " -s"运行脚本

依次执行以上步骤，就可以查看单测覆盖率了。

注：XCode统计覆盖率会统计程序启动所有运行过的方法，需要屏蔽掉AppDelegate中的didFinishLaunch。用category覆盖didFinishLaunch方法就可以达到目的。从而提高覆盖率计算的准确性。

----
以上为个人经验，欢迎补充欢迎指正。😊
