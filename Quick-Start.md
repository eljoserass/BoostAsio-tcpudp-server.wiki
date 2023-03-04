# Network

QuickStart
----------

  

### First Init the Server

  

After all, has been compiled, import the sources.

You will need to declare the following variables to pass as variables:

  

**boost::asio::io\_context**

**AbstractECS\***

  

```plain
boost::asio::io_context io_context;
AbstractECS* ptr;
ptr = &yourObjectWithTheGame;
```

  

**Initi the thread pool for all the game**s

```cpp
GameManager *gameManager = new GameManager();
```

**To create an instance of a game you will do this**

```cpp
gamemanager->startGame("room1", 1234, io_context, ptr);
// !!! remember your choices. it should always be the same, client will now the available rooms
// by  a "hardcoded" class inside of it, so if these change, the client will not now where to
// connect to
```

std::string room\_name ➝ self explanatory

int port ➝an available UDP port

io\_context ➝will be read as a reference to initialize all network dependencies

ptr ➝ ptr to the object you will write all the info of the gameplay, useful because we can have multiple rooms with different initialized games with different difficulties and stuff like that

  

You never repeat a port. You can create as many instances as you want as long you use different available ports.

  

**IMPORTANT**

At the end of it, you will always need to do this.

  

```cpp
    io_context.run();

    gamemaanager->joinThreads();
```

io\_context enable the server to start doing operations and works as the loop.

  

joinThreads when a game is finished join it into the main thread.

  

**Inherit from AbstractECS**

  

```cpp
class AbstractECS {
    public:
        virtual void logic(std::shared_ptr<std::string> &clientMessage,   std::shared_ptr<std::string>& ECSResponse,  std::shared_ptr<bool>& isGameReady) = 0;
       
        void block(std::shared_ptr<bool>& isGameRead) {
            while (!*isGameReady) {}
        }

        virtual void run(std::shared_ptr<std::string> &clientMessage, std::shared_ptr<std::string>& ECSResponse,  std::shared_ptr<bool>& isGameReady) {
            block(isGameReady);
            while(true)
                logic(clientMessage, ECSResponse, isGameRead);
        }


};
```

Lets talk about the **logic (**std::shared\_ptr<std::string> &clientMessage, std::shared\_ptr<std::string>& ECSResponse, std::shared\_ptr<bool>& isGameRead)

  

As a virtual method, this is what you will rewrite as you wish. You will receive three shared ptrs, for reading and writing communication.

  

clientMessage ➝ this is what you will receive from the client that sent a command, (inputs of the key etc, player is ready, stuff like that)

  

ECSResponse ➝ in here you will write whatever you processed from that input, and update the state of the entities, note that you will have to parse whatever you have in the ecs into a string format,

  

isGameReady ➝ this is used to know when all the players in a game hit ready, and when they are that is when your logic function will start to be called. It can also be used to set that a game is paused.

  

players (Maybe Future?) ➝ a number of players, or ids, for when the player's entity are created.

  

The logic function is called constantly inside a while(true), however, can easily be changed for it to have the loop inside in case you want to execute some logic on initialization.

  

Example:

```cpp
class RTYPE: public AbstractECS {
    public:
        RTYPE(){

        }
        void logic(std::shared_ptr<std::string> &clientMessage, std::shared_ptr<std::string>& ECSResponse,  std::shared_ptr<bool>& isGameReady) {
            sleep(1);
            *ECSResponse = " THIS IS SENT FROM ECS (IN MAIN) TO CLIENT " + std::to_string(rand());
            
            std::cout << "hello from ECS, this is what the client said: " << clientMessage->c_str() << std::endl;
            std::cout << "ECS says to client " << *ECSResponse << std::endl;
        }
};
```

  

  

### Second Integrate into your Client

  

Init the class

```cpp
NewClientServer *clientServer = new NewClientServer();
```

  

To read The available rooms (the little trick)

```cpp
std::vector<AvailableRoom*> rooms = clientServer->available_rooms;
```

  

**The AvailableRoom data structure**

```cpp
class AvailableRooms {
    public:

        AvailableRooms(const char* ipParam, const char* portParam, const char* nameParam, const char* difficultyParam, const char *maxPlayersParam) {
        }

        std::string ip;
        std::string port;
        std::string name;
        std::string difficulty;
        std::string max_players;
};
```

So you will basically have an array of rooms with all that info, don't mind about initialization

  

So, you displayed all those rooms, in sequential order, the users the select the room he wants to play into it will be:

```cpp
int selectedRoom = do you thing to get this value    

clientServer->startGame(selectedRoom);
clientServer->listen(); // non blocking don't worry
```

To read what the server says to you (gamestate of the ecs maybe some commands):

```cpp
clientServer->udpClient->response
```

  

you will send commands of the inputs of the user directly by passing the representative screen like so

  

then your code will probably would look something like this

  

```plain
while(windows.isOpen) {
  // a bunch of stuff idk
  std::string message = transformInputToString(input);
   clientServer->dpClient->sendCommand(message);
}
```

**IMPORTANT**

You have to this after your while(isopen) in order to join the thread when process finished

```plain
clientServer->join();
```