
build.gradle ( grootegi )
```` bash
implementation 'org.springframework.boot:spring-boot-starter-web'
	implementation 'org.springframework.boot:spring-boot-starter-websocket'
	implementation group: 'org.webjars', name: 'stomp-websocket', version: '2.3.3-1'

````

빌드 그래들 설정해주기

WebSocketConfig.java
```` bash

package grooteogi.config;

import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.socket.WebSocketHandler;
import org.springframework.web.socket.config.annotation.EnableWebSocket;
import org.springframework.web.socket.config.annotation.WebSocketConfigurer;
import org.springframework.web.socket.config.annotation.WebSocketHandlerRegistry;

@RequiredArgsConstructor
@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

  private final WebSocketHandler webSocketHandler;

  @Override
  public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
    registry.addHandler(webSocketHandler, "ws/chat").setAllowedOrigins("*");
  }
}

````
websocket 사용을 위한 configuration


ChatController.java
```` bash

package grooteogi.socket;

import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RequiredArgsConstructor
@RestController
@RequestMapping("/chat")
public class ChatController {

  private final ChatService chatService;

  @PostMapping
  public ChatRoom createRoom(@RequestBody String name) {
    return chatService.createRoom(name);
  }

  @GetMapping
  public List<ChatRoom> findAllRoom() {
    return chatService.findAllRoom();
  }
}

````
채팅을 위한 방 생성과 방 목록 조회

ChatService.java
```` bash
package grooteogi.socket;

import com.fasterxml.jackson.databind.ObjectMapper;
import java.io.IOException;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.UUID;
import javax.annotation.PostConstruct;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.web.socket.TextMessage;
import org.springframework.web.socket.WebSocketSession;

@Slf4j
@RequiredArgsConstructor
@Service
public class ChatService {
  private final ObjectMapper objectMapper;
  private Map<String, ChatRoom> chatRooms;

  @PostConstruct
  private void init() {
    chatRooms = new LinkedHashMap<>();
  }

  public List<ChatRoom> findAllRoom() {
    return new ArrayList<>(chatRooms.values());
  }

  public ChatRoom findByRoomId(String roomId) {
    return chatRooms.get(roomId);
  }

  public ChatRoom createRoom(String name) {
    String randomId = UUID.randomUUID().toString();
    ChatRoom chatRoom = ChatRoom.builder()
        .roomId(randomId)
        .name(name)
        .build();
    chatRooms.put(randomId, chatRoom);
    return chatRoom;
  }

  public <T> void sendMessage(WebSocketSession session, T message) {
    try {
      session.sendMessage(new TextMessage(objectMapper.writeValueAsString(message)));
    } catch (IOException e) {
      log.error(e.getMessage(), e);
    }
  }
}

````
Map을 이용해 roomId와 chatRoom 저장

ChatRoom.java
```` bash
package grooteogi.socket;

import grooteogi.socket.ChatMessage.MessageType;
import java.util.HashSet;
import java.util.Set;
import lombok.Builder;
import lombok.Getter;
import org.springframework.web.socket.WebSocketSession;

@Getter
public class ChatRoom {

  private String roomId;
  private String name;
  private Set<WebSocketSession> sessions = new HashSet<>();

  @Builder
  public ChatRoom(String roomId, String name) {
    this.roomId = roomId;
    this.name = name;
  }

  public void handlerActions(WebSocketSession session, ChatMessage chatMessage, ChatService chatService) {
    if (chatMessage.getType().equals(MessageType.ENTER)) {
      sessions.add(session);
      chatMessage.setMessage(chatMessage.getSender() + "님이 입장했습니다.");
    }
    sendMessage(chatMessage, chatService);
  }

  private <T> void sendMessage(T message, ChatService chatService) {
    sessions.parallelStream()
        .forEach(session -> chatService.sendMessage(session, message));
  }
}

````
ChatRoom entity 클래스 정의


ChatMessage.java
```` bash

package grooteogi.socket;

import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class ChatMessage {

  public enum MessageType {
    ENTER, TALK
  }

  private MessageType type;
  private String roomId;
  private String sender;
  private String message;
}

````
ChatMessage DTO 클래스 정의


WebSocketHandler.java
```` bash
package grooteogi.socket;

import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;
import org.springframework.web.socket.TextMessage;
import org.springframework.web.socket.WebSocketSession;
import org.springframework.web.socket.handler.TextWebSocketHandler;

@Slf4j
@RequiredArgsConstructor
@Component
public class WebSocketHandler extends TextWebSocketHandler {

  private final ObjectMapper objectMapper;
  private final ChatService chatService;

  @Override
  protected void handleTextMessage(WebSocketSession session, TextMessage message) throws Exception {
    String payload = message.getPayload();
    log.info("{}", payload);
    ChatMessage chatMessage = objectMapper.readValue(payload, ChatMessage.class);

    ChatRoom chatRoom = chatService.findByRoomId(chatMessage.getRoomId());
    chatRoom.handlerActions(session, chatMessage, chatService);
  }
}

````