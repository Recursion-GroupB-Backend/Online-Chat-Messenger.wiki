# 設計

## クラス図
```mermaid

classDiagram
    class Server {
      -tcp_address
      -udp_address
      -tcp_sokcet: socket.socket
      -udp_socket: socket.socket
      -rooms: map
      +start()
      +create_room
      +assign_room
      +create_user
      +receiveMessages()
      +relay_message()
      +close()
    }

    class Client {
      -tcp_address
      -udp_address
      -tcp_sokcet: socket.socket
      -udp_socket: socket.socket
      +send_message()
      +receive_message()
      +close()
    }

    class ChatRoom {
      -roomName: String
      -users: Map
      +add_user()
      +remove_user()
      +broadcastMessage()
    }

    class User {
      -user_name: String
      -address: String
      -token: String
      -last_active
      -udp_socket: socket.socket
      -member_type: String
      +send_message()
   }

  
    Server *-- "*" ChatRoom: has
    ChatRoom *-- "*" User: has