# 使用方法
### 在asp.net core中
~~~ csharp
public IServiceProvider ConfigureServices(IServiceCollection services)
{
   services.AddMvc();
    services.AddRabbitMQBus("amqp://guest:guest@192.168.0.252:5672/");
    //OR
    services.AddRabbitMQBus("amqp://guest:guest@192.168.0.252:5672/", options =>
    {
        //关闭网络自动恢复
        options.AutomaticRecoveryEnabled = false;
        //开启持久化消息
        options.Persistence = true;
    });
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env, RabbitMQBusService busService)
{
   //订阅
   busService.Subscribe<Person>();
   //OR
   busService.AutoSubscribe();
}
~~~
### 订阅处理方法
~~~ csharp
[Queue("rabbitmq.bus.dev.test", ExchangeName = "", RoutingKey = "")]
public class Person
{
    public string Name { set; get; }
}
public class PersonHandler : IRabbitMQBusHandler<Person>
{
    public Task Handle(Person message)
    {
        Console.WriteLine($"收到消息:{message.Name}");
        return Task.CompletedTask;
    }
}
~~~
### 发送消息
~~~ csharp
[Route("api/v1/[controller]")]
public class IndexController : Controller
{
   private readonly RabbitMQBusService _rabbit;
   public IndexController(RabbitMQBusService rabbit)
   {
      _rabbit = rabbit ?? throw new ArgumentNullException(nameof(rabbit));
   }
   [HttpPost]
   public async Task<IActionResult> Send()
   {
      _rabbit.Publish("交换机名","队列名", new { Name = "Hello RabbitMQ" },"路由Key");
      //OR
      _rabbit.Publish(new Person{ Name = "Hello RabbitMQ" });
   }
}
~~~