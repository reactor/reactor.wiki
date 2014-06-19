My dad has always worked on cars. He was a teenager in the '50s and '60s and he's raced them, restored them, and rebuilt engines from the pistons out. He has an enormous toolbox in his shop that contains thousands of different kinds of tools. Some are generic, like wrenches with a box end that could be used to loosen or tighten a bolt on just about anything. But some are extremely specific. A flywheel puller is a good example. It's a tool that's used for only one thing: to remove a flywheel from a shaft. You can't get them off any other way. They pull up on the edges of the wheel while a bolt in the middle pushes on the shaft and the tool will pull the flywheel right off. It's a very specialized tool for a single purpose but you simply can't do the job any other way without that tool. If you tried, you'd destroy the flywheel, the shaft, or both.

Reactor is much like my dad's shop toolbox. It contains a bunch of tools to apply to all kinds of problems. Some of those tools are very generic and can be applied to any number of problems and some of those tools are very specially-tailored to address a single problem because when you have that specific problem, you need a specific tool, not a generic one. 

### Reactor is a set of box-end wrenches

Modern applications operate under a different set of demands than did applications of a few years ago. If you think back 5 or 6 years, most "web" applications were some mix of static resources, HTML templating, server-side business logic, and probably a hefty dose of JavaScript. Updates to the state of a component on the server had to be round-tripped via POST or behind-the-scenes JavaScript.

Today's applications look strikingly different. Static resources are usually served from a CDN like Amazon's CloudFront. There's a server-side component that doesn't do nearly as much work on the server as its ancestor did. The HTML page or smartphone is passing along state data to a message bus of some sort or saving it into a data store for an out-of-band process which analyzes the data and makes decisions about what's happening.

Smartphones have changed the demands on server-side architectures because of the way apps are built for them. Rather than being largely web-based, apps now rely on microservices that interact with the app in a very specific way. They might provide a little bit of business logic, but they essentially store state data for use by the device at a later time. A background batch job that moves data from one place to another within the infrastructure could also deal with the data.

### Apps Gone Wild

Imagine you've written an iOS app that uses social media to help users locate other people who are attending the same event they are. Your server-side component will be receiving little chunks of geolocation data from the app that you need to quickly and efficiently correlate to the data coming in from other user's smartphones and then correlate that data to known events in all the user's social feeds. It's too expensive to save everything to a database first and then run a SQL query to get the results you need. The user won't wait that long for an answer. 

Reactor provides you a set of tools that will allow you to meet these demands in a way that is succinct and powerful and results in very little code. Reactor is lambda-friendly so you can define most of the aspects of your microservice directly into a single configuration class.

If we were writing this application using Spring Boot and wanted to start a Netty-based HTTP server to expose extremely high-throughput REST services, we could wire most of the application right inside our `@Bean` methods.

```java
@Configuration
@ComponentScan
@EnableAutoConfiguration
@EnableReactor
public class GeofenceMicroserviceApplication {

	@Bean
	public Reactor geoEvents(Environment env,
	                         GeoFenceService geoFences,
	                         Logger log) {
		Reactor reactor = Reactors.reactor(env);

		reactor.on($("geo.update"), (Event<GeoData> ev) -> {
			GeoData geoData = ev.getData();
			GeoFence geoFence = geoFences.find(geoData.getAccountId());

			if (null != geoFence && geoFence.contains(geoData)) {
				log.info("Within a GeoFence!");
			}
		});

		return reactor;
	}

}
```

This sets up a `Reactor`, assigns a `Consumer<Event<GeoData>>` implemented as a lambda to respond to events published using the `geo.update` key. The consumer invokes an external `GeoFenceService` to discover if the account holder has already entered a `GeoFence` previously and does something special if they are still bounded by that `GeoFence`.

Without an event-driven architecture, this type of application would be much more complicated to build and configure. The HTTP portion is a little longer than this because we have to set up the plumbing. But the handler that responds to HTTP requests is pretty simple:


```java
	@Bean
	public Consumer<NetChannel<HttpRequest, HttpResponse>> requestHandler(Reactor geoEvents,
	                                                                      ObjectMapper mapper,
	                                                                      Logger log) {
		DefaultFullHttpResponse resp = new DefaultFullHttpResponse(HttpVersion.HTTP_1_1, HttpResponseStatus.OK);
		HttpHeaders headers = resp.headers();
		headers.set(HttpHeaders.Names.HOST, "localhost:3000");
		headers.set(HttpHeaders.Names.CONTENT_LENGTH, 0);

		return ch -> ch.receive(req -> {
			ByteBuf content = ((FullHttpRequest) req).content();
			byte[] bytes = new byte[content.readableBytes()];
			content.readBytes(bytes);

			try {
				GeoData geoData = mapper.readValue(bytes, GeoData.class);
				log.info("Read {}", geoData);
				geoEvents.notify("geo.update", Event.wrap(geoData));
			} catch (IOException e) {
				e.printStackTrace();
			}

			return resp.copy();
		});
	}
```

We're defining a `Consumer` that will be wired into the HTTP server so that new requests get automatically deserialized from JSON into a `GeoData` object and then we notify the `geoEvents` `Reactor` using the special key `geo.update`. We're using Reactor's capability of being a highly-effecient event bus to communicate events from our web/REST layer into our application layer.

We could take this a step farther and add additional server types. We could start a WebSocket and STOMP server, both on different ports, and publish data coming into those servers into our shared `Reactor` so that the single `Consumer` responsible for aggregating `GeoData` updates gets notified of an event no matter what system the event originated in. This loose coupling of components allows the developer great flexibility in architecting and deploying their application.
