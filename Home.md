# 設計

## アクティビティ図
```mermaid
graph TD
    A[スタート] --> B[名前入力]
    B --> C[CLI]
    B --> D[GUI]
    B --> Z[プログラム終了]
    C -- TCP通信 --> E[チャットルーム作成]
    C -- TCP通信 --> F[チャットルーム参加]
    E -- UDP通信 --> G[チャット]
    F --> H[ルーム名入力]
    H -- UDP通信 --> G
    G --> Z[チャット終了]
```


## シーケンス図
### チャットルームの作成

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Client: ユーザー名入力、
    Client->>Client: チャットルーム名入力、
    Client->>Server: TCP接続要求（ユーザー名、ルーム情報、リクエストコード）
    Server->>Server: ユーザーとトークン生成
    Server->>Server: チャットルームの生成
    Server->>Client: TCP応答（トークン、ステータス）
    Client->>Server: UDP接続要求（トークン）
    Server->>Server: トークン検証とルームへの追加
    Server->>Client: UDP応答（接続確認）
    loop メッセージ交換
        Client->>Server: UDPメッセージ送信
        Server->>Client: UDPメッセージ中継
    end
    Client->>Server: チャット終了（切断要求）
    Server->>Server: ユーザーとトークン削除
```

### チャットルーム参加

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Client: ユーザー名入力、
    Client->>Client: チャットへ参加、
    Client->>Client: 参加するルーム名の入力、
    Client->>Server: TCP接続要求（ユーザー名、ルーム情報、リクエストコード）
    Server->>Server: ユーザーとトークン生成
    Server->>Server: チャットルームの生成
    Server->>Client: TCP応答（トークン、ステータス）
    Client->>Server: UDP接続要求（トークン）
    Server->>Server: トークン検証とルームへの追加
    Server->>Client: UDP応答（接続確認）
    loop メッセージ交換
        Client->>Server: UDPメッセージ送信
        Server->>Client: UDPメッセージ中継
    end
    Client->>Server: チャット終了（切断要求）
    Server->>Server: ユーザーとトークン削除
```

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
      +create_room()
      +assign_room()
      +create_user()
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
      +check_timeout()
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