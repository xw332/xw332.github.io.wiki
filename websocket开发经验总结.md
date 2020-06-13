STOMP即Simple (or Streaming) Text Orientated Messaging Protocol，简单(流)文本定向消息协议，它提供了一个可互操作的连接格式，允许STOMP客户端与任意STOMP消息代理（Broker）进行交互。STOMP协议由于设计简单，易于开发客户端，因此在多种语言和多种平台上得到广泛地应用。

StompJS使用文档总结

https://www.cnblogs.com/goloving/p/10746378.html


STOMP和WebSocket

https://blog.csdn.net/m0_37542889/article/details/83750665


StompJS v4.0.8 以下的问题

在发ping消息的时候，没有判断connect状态，在5.x版本以上修复了。

websocket.close() 之后不会立刻触发onclose回调，会等待服务端响应超时。如果此时不想等待，提前重连，可以不用等待onclose，直接connect就可以。