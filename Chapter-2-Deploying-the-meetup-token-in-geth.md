Solidity code
```js
pragma solidity ^0.4.19;


// Based on https://github.com/axiomzen/cryptokitties-bounty/blob/master/contracts/KittyAccessControl.sol
contract MeetupAccessControl {

  // The addresses of the accounts (or contracts) that can execute actions within each roles.
  address public organiserAddress;
  address public assistantAddress_1;
  address public assistantAddress_2;
  bool paused = false;

  /// Access modifier for organiser-only functionality
  modifier onlyOrganiser() {
      require(msg.sender == organiserAddress);
      _;
  }

  /// Access modifier for organiser-only functionality
  modifier onlyAssistant() {
      require(
        msg.sender == organiserAddress ||
        msg.sender == assistantAddress_1 ||
        msg.sender == assistantAddress_2
      );
      _;
  }

  /// @dev Assigns a new address to act as the assistant. Only available to the current CEO.
  /// @param _newAssistant The address of the new assistant
  function setAssistant_1(address _newAssistant) public onlyAssistant {
      require(_newAssistant != address(0));

      assistantAddress_1 = _newAssistant;
  }

  /// @dev Assigns a new address to act as the assistant. Only available to the current CEO.
  /// @param _newAssistant The address of the new assistant
  function setAssistant_2(address _newAssistant) public onlyAssistant {
      require(_newAssistant != address(0));

      assistantAddress_2 = _newAssistant;
  }


  /// @dev Assigns a new address to act as the organiser. Only available to the current organiser.
  /// @param _newOrganiser The address of the new organiser
  function setOrganiser(address _newOrganiser) public onlyOrganiser {
      require(_newOrganiser != address(0));

      organiserAddress = _newOrganiser;
  }

  /// @dev Modifier to allow actions only when the contract IS NOT paused
  modifier whenNotPaused() {
      require(!paused);
      _;
  }

  /// @dev Modifier to allow actions only when the contract IS paused
  modifier whenPaused {
      require(paused);
      _;
  }

  /// @dev Called by any "assistant" role to pause the contract. Used only when
  ///  a bug or exploit is detected and we need to limit damage.
  function pause() public onlyAssistant whenNotPaused {
      paused = true;
  }

  /// @dev Unpauses the smart contract. Can only be called by the CEO, since
  ///  one reason we may pause the contract is when CFO or COO accounts are
  ///  compromised.
  function unpause() public onlyOrganiser whenPaused {
      // can't unpause if contract was upgraded
      paused = false;
  }

}


contract MeetupBase is MeetupAccessControl {
    /*** EVENTS ***/

    // @dev The Creation event is fired whenever a new meetup event comes into existence. 
    //      These meetup events are created by event organiser or assistants 
    event MeeupEventCreated(uint64 startTime, uint8 maxCapacity);
    event UserCreated(uint64 userCreateTime, uint256 userId, bytes32 userName);


    // /*** DATA TYPES ***/

    struct Meetup {
        // The timestamp from the block when the meetup event is created.
        uint64 createTime;

        // The timestamp from the block when the meetup event is scheduled to start.
        uint64 startTime;

        // Capacity of the meeting.
        uint8 maxCapacity;

        // User ID of the presenters.
        // uint256[] presenters;

        // User ID of people who register for the event.
        // Only the top maxCapacity people will be able to enter.
        // The rest will be on the waiting list.
        // uint256[] registrationList;

        // bytes32[] registeredUserNames;
    }

    struct User {
        uint64 userCreateTime;
        address userAddress;
        bytes32 userName;
        // uint256 userPoints;
        bool hasDeregistered;                
    }

    /*** STORAGE ***/

    /// @dev An array containing the Meetup struct for all Meetups in existence. 
    Meetup[] public meetups;

    User[] public users;

    /// @dev A mapping from user address to points
    // mapping (address => uint256) public addressToPoints;

    // Here we store the names. Make it public to automatically generate an
    // accessor function named 'users' that takes a fixed-length string as argument.
    mapping (bytes32 => address) public userToAddress;
    mapping (address => bytes32) public addressToUser;

    // /// @dev An array containing food options
    // bytes32[] public foodOptions;
    // // Mapping from food name to number of votes
    // mapping (bytes32 => uint8) public foodToVotes;




    // Initialise contract with the owner taking all three roles
    // These can later be transferred to the right person
    function MeetupBase() public {
        organiserAddress = msg.sender;
        assistantAddress_1 = msg.sender;
        assistantAddress_2 = msg.sender;
        // foodOptions = [bytes32("nothing"), "pizza", "sushi", "salad", "burito", "subway"];
    }


    function createUser(bytes32 _userName) public returns (uint256) {
        require(msg.sender != 0 && _userName != "");

        User memory _user = User({
            userCreateTime: uint64(now),
            userAddress: msg.sender,
            userName: _userName,
            // userPoints: 100,
            hasDeregistered: false  
        });

        uint256 userId = users.push(_user) - 1 ;
        UserCreated(uint64(now), userId, _userName);
        return userId;
    }

    // function deregisterUser(uint256 _id) public returns (bool) {
    //     require(users[_id].userAddress == msg.sender);        
    //     users[_id].hasDeregistered = true;
    // }

    /// @notice Returns all the relevant information about a specific user.
    /// @param _id The ID of the user of interest.
    function getUser(uint256 _id)
        public
        view
        returns (
        uint64 userCreateTime,
        address userAddress,
        bytes32 userName,
        // uint256 userPoints,
        bool hasDeregistered
    ) {
        User storage user = users[_id];
        
        userCreateTime = user.userCreateTime;
        userAddress = user.userAddress;
        userName = user.userName;
        // userPoints = user.userPoints;
        hasDeregistered = user.hasDeregistered;        
    }

    // Register the provided name with the caller address.
    // Also, we don't want them to register "" as their name.
    function registerUser(bytes32 name) public {
        // require(
        //     msg.sender == userToAddress[name] ||
        //     msg.sender == organiserAddress ||
        //     msg.sender == assistantAddress_1 ||
        //     msg.sender == assistantAddress_2
        // );
        
        if(userToAddress[name] == 0 && name != ""){
            addressToUser[msg.sender] = name;
            userToAddress[name] = msg.sender;            
            // addressToPoints[msg.sender] = 100;
        }
    }

    // Deregister the provided name with the caller address.
    // Only user him/herself or assistants can deregister a user
    function deregisterUser(bytes32 name) public onlyAssistant {        
        // require(
        //     msg.sender == users[name] ||
        //     msg.sender == organiserAddress ||
        //     msg.sender == assistantAddress_1 ||
        //     msg.sender == assistantAddress_2
        // );
        if(userToAddress[name] != 0 && name != ""){
            addressToUser[msg.sender] = "";
            userToAddress[name] = 0x0;
        }
    }

  //   function addFoodOption(bytes32 _food) public onlyAssistant {
  //       require(_food != '');

  //       // Can't add the same food twice
  //       for (uint i = 0; i < foodOptions.length; i++) {
  //           if (foodOptions[i] == _food) {
  //               revert();
  //           }
  //       }

  //       foodOptions.push(_food);
  //   }

  //   function removeFoodOption(bytes32 _food) public onlyAssistant {
  //       require(_food != '' && _food != 'nothing');

  //       // Has to be in the food option list to be removed
  //       bool isListedFood = false;
  //       for (uint i = 0; i < foodOptions.length; i++) {
  //           if (foodOptions[i] == _food) {
  //               isListedFood = true;

  //               // can't remove the food option if there's only one option left!
  //               if (foodOptions.length > 1) {
  //                   // shift the last entry to the deleted entry
  //                   foodOptions[i] = foodOptions[foodOptions.length-1];                    

  //                   // delete the last entry
  //                   delete(foodOptions[foodOptions.length-1]);                    

  //                   // update length
  //                   foodOptions.length--;                    
  //               }                
  //           }
  //       }      
  //       require(isListedFood);
  //   }

  //   /// @dev Computes the winning food option taking all
  //   /// previous votes into account.
  //   function getWinningFood() public view
  //           returns (bytes32 winningFood_)
  //   {
  //       uint winningVoteCount = 0;
  //       for (uint p = 0; p < foodOptions.length; p++) {
  //           if (foodOptions[p] != "nothing" &&
  //               foodToVotes[foodOptions[p]] > winningVoteCount) {
  //               winningVoteCount = foodToVotes[foodOptions[p]];
  //               winningFood_ = foodOptions[p];
  //           }
  //       }
  //   }

  //   /// @dev Clear food votes in preparation for the next round of voting    
  //   function clearFoodVotes() public onlyAssistant             
  //   {        
  //       for (uint p = 0; p < foodOptions.length; p++) {
  //           foodToVotes[foodOptions[p]] = 0;            
  //       }
  //   }

    // @param _timeUntilMeetup Time until the scheduled meeting start time
    // @param _maxCapacity Maximum capacity of the meeting.
    // @param _presenters Addresses of presenters.
    // @param _food food voted by the creator
    function createMeetup (            
        uint64 _startTime,        
        uint8 _maxCapacity
        // uint256[] _presenters
        // bytes32 _food
    )
        public
        onlyAssistant() 
        returns (uint256)
    {
        // // Check if the food option is valid
        // bool isValidFood = false;
        // require(_food != '');
        // for (uint j = 0; j < foodOptions.length; j++) {
        //     if (foodOptions[j] == _food) {
        //         isValidFood = true;
        //     }
        // }
        // require(isValidFood);

        // foodToVotes[_food] += 1;


        // Can't create a meetup in the past
        require(uint64(_startTime) > uint64(now));

        // Must have at least 1 extra spot
        // require(_maxCapacity > _presenters.length);

        // // uint256[] memory _registrationList = _presenters;
        // uint256[] memory _registrationList = new uint256[](_maxCapacity);
        // // bytes32[] memory _registeredUserNames = new bytes32[](_presenters.length);
        // bytes32[] memory _registeredUserNames = new bytes32[](_maxCapacity);

        // Map address to names
        // for (uint i = 0; i < _presenters.length; i++) {
        //     // _registeredUserNames[i] = addressToUser[_presenters[i]];
        //     _registeredUserNames[i] = users[_presenters[i]].userName;
        // }        

        
        Meetup memory _meetup = Meetup({            
            createTime: uint64(now),
            startTime: uint64(_startTime),
            maxCapacity: _maxCapacity
            // presenters: _presenters,
            // registrationList: _registrationList,
            // registeredUserNames: _registeredUserNames            
        });

        uint256 newMeetupId = meetups.push(_meetup) - 1 ;

        // emit the meetup event creation event
        MeeupEventCreated(_startTime, _maxCapacity);

        return newMeetupId;
    }


//   function getPresenters(uint i) public view returns (uint256[]){
//     return meetups[i].presenters;
//   }

    // function getRegistrationList(uint i) public view returns (uint256[]){
    //     return meetups[i].registrationList;
    // }

    // function getRegisteredUserNames(uint i) public view returns (bytes32[]){
    //     return meetups[i].registeredUserNames;
    // }

    // function getFoodOptionCount() public view returns (uint256) {
    //     return foodOptions.length;
    // }


    function getUserId() internal view returns (uint256) {
      bool isValidUser = false;
      uint256 userId;
      for (uint i = 0; i < users.length; i++) {
        if (users[i].userAddress == msg.sender && 
          users[i].hasDeregistered == false) {
          isValidUser = true;
          userId = i;
        }
      }  
      require(isValidUser);

      return userId;
    }
    
    // // function joinNextMeetup(bytes32 _food)
    // function joinNextMeetup()
    //     public                
    //     // returns (bool)
    // {
    //     // require(userToAddress[_userName] == msg.sender);
    //     // require(userToAddress[_userName] != address(0));        
    //     // require(addressToUser[msg.sender] > 0);        
    //     uint256 _userId = getUserId();

    //     // Check if the food option is valid
    //     // bool isValidFood = false;
    //     // require(_food != '');
    //     // for (uint j = 0; j < foodOptions.length; j++) {
    //     //     if (foodOptions[j] == _food) {
    //     //         isValidFood = true;
    //     //     }
    //     // }
    //     // require(isValidFood);

    //     // foodToVotes[_food] += 1;

    //     uint256 _meetupId = meetups.length - 1;
    //     Meetup storage _meetup = meetups[_meetupId];

    //     // Can't join a meetup that has already started.
    //     require(now < _meetup.startTime);        

    //     // Can't join twice
    //     for (uint i = 0; i < _meetup.registrationList.length; i++) {
    //         if (_meetup.registrationList[i] == _userId) {
    //             revert();
    //         }
    //     }      

    //     // bytes32 _userName = addressToUser[msg.sender];
    //     bytes32 _userName = users[_userId].userName;
    //     _meetup.registrationList.push(_userId);
    //     _meetup.registeredUserNames.push(_userName);

    //     // deduct deposit
    //     // addressToPoints[msg.sender] = addressToPoints[msg.sender] - 50;

    // }

    // function leaveNextMeetup ()
    //     public           
    //     // returns (bool)
    // {
    //     // Can't leave a meetup that has already started.
    //     require(now < _meetup.startTime);        

    //     // Have to be a registered user
    //     // require(addressToUser[msg.sender] > 0);        
    //     uint256 _userId = getUserId();

    //     uint256 _meetupId = meetups.length - 1;
    //     Meetup storage _meetup = meetups[_meetupId];

    //     // Have to be registered to leave
    //     bool hasJoined = false;
    //     for (uint i = 0; i < _meetup.registrationList.length; i++) {
    //         if (_meetup.registrationList[i] == _userId) {
    //             hasJoined = true;

    //             // can't leave the meetup if there's only one person!
    //             if (_meetup.registrationList.length > 1) {
    //                 // shift the last entry to the deleted entry
    //                 _meetup.registrationList[i] = _meetup.registrationList[_meetup.registrationList.length-1];
    //                 _meetup.registeredUserNames[i] = _meetup.registeredUserNames[_meetup.registrationList.length-1];

    //                 // delete the last entry
    //                 delete(_meetup.registrationList[_meetup.registrationList.length-1]);
    //                 delete(_meetup.registeredUserNames[_meetup.registrationList.length-1]);

    //                 // update length
    //                 _meetup.registrationList.length--;
    //                 _meetup.registeredUserNames.length--;
    //             }                
    //         }
    //     }      
    //     require(hasJoined);
    // }

    function getMeetupCount () public view returns (uint256) {
        return meetups.length;
    }
  

}
```

Paste this into Remix

Go to settings => General settings => enable optimization

Compile => Meetupbase => details => WEB3DEPLOY

```js
var meetupbaseContract = web3.eth.contract([{"constant":true,"inputs":[],"name":"organiserAddress","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"name","type":"bytes32"}],"name":"registerUser","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"uint256"}],"name":"users","outputs":[{"name":"userCreateTime","type":"uint64"},{"name":"userAddress","type":"address"},{"name":"userName","type":"bytes32"},{"name":"hasDeregistered","type":"bool"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"","type":"uint256"}],"name":"meetups","outputs":[{"name":"createTime","type":"uint64"},{"name":"startTime","type":"uint64"},{"name":"maxCapacity","type":"uint8"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"unpause","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"name","type":"bytes32"}],"name":"deregisterUser","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"getMeetupCount","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_startTime","type":"uint64"},{"name":"_maxCapacity","type":"uint8"}],"name":"createMeetup","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"bytes32"}],"name":"userToAddress","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newAssistant","type":"address"}],"name":"setAssistant_1","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[],"name":"pause","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_newOrganiser","type":"address"}],"name":"setOrganiser","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_userName","type":"bytes32"}],"name":"createUser","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"_id","type":"uint256"}],"name":"getUser","outputs":[{"name":"userCreateTime","type":"uint64"},{"name":"userAddress","type":"address"},{"name":"userName","type":"bytes32"},{"name":"hasDeregistered","type":"bool"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"assistantAddress_1","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newAssistant","type":"address"}],"name":"setAssistant_2","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"assistantAddress_2","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"","type":"address"}],"name":"addressToUser","outputs":[{"name":"","type":"bytes32"}],"payable":false,"stateMutability":"view","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"anonymous":false,"inputs":[{"indexed":false,"name":"startTime","type":"uint64"},{"indexed":false,"name":"maxCapacity","type":"uint8"}],"name":"MeeupEventCreated","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"userCreateTime","type":"uint64"},{"indexed":false,"name":"userId","type":"uint256"},{"indexed":false,"name":"userName","type":"bytes32"}],"name":"UserCreated","type":"event"}]);
var meetupbase = meetupbaseContract.new(
   {
     from: web3.eth.accounts[0], 
     data: '0x60606040526000600260146101000a81548160ff021916908315150217905550341561002a57600080fd5b336000806101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555033600160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555033600260006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff1602179055506117b1806100fb6000396000f3006060604052600436106100fc576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806304e3c9b8146101015780632dc0325914610156578063365b98b21461017d57806337026ae1146102155780633f4ba83a14610288578063475469701461029d578063539f7fb7146102c45780635fc0aca2146102ed5780636c88beeb1461033a57806377bdfc57146103a15780638456cb59146103da5780638c4b0e7e146103ef578063abf7bfd814610428578063b0467deb14610463578063c8ded43e146104fb578063d923192714610550578063d92a174514610589578063edf53886146105de575b600080fd5b341561010c57600080fd5b610114610633565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200191505060405180910390f35b341561016157600080fd5b61017b600480803560001916906020019091905050610658565b005b341561018857600080fd5b61019e6004808035906020019091905050610769565b604051808567ffffffffffffffff1667ffffffffffffffff1681526020018473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200183600019166000191681526020018215151515815260200194505050505060405180910390f35b341561022057600080fd5b61023660048080359060200190919050506107e9565b604051808467ffffffffffffffff1667ffffffffffffffff1681526020018367ffffffffffffffff1667ffffffffffffffff1681526020018260ff1660ff168152602001935050505060405180910390f35b341561029357600080fd5b61029b610854565b005b34156102a857600080fd5b6102c26004808035600019169060200190919050506108e7565b005b34156102cf57600080fd5b6102d7610b06565b6040518082815260200191505060405180910390f35b34156102f857600080fd5b610324600480803567ffffffffffffffff1690602001909190803560ff16906020019091905050610b13565b6040518082815260200191505060405180910390f35b341561034557600080fd5b61035f600480803560001916906020019091905050610d92565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200191505060405180910390f35b34156103ac57600080fd5b6103d8600480803573ffffffffffffffffffffffffffffffffffffffff16906020019091905050610dc5565b005b34156103e557600080fd5b6103ed610f50565b005b34156103fa57600080fd5b610426600480803573ffffffffffffffffffffffffffffffffffffffff16906020019091905050611094565b005b341561043357600080fd5b61044d60048080356000191690602001909190505061116e565b6040518082815260200191505060405180910390f35b341561046e57600080fd5b610484600480803590602001909190505061133f565b604051808567ffffffffffffffff1667ffffffffffffffff1681526020018473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200183600019166000191681526020018215151515815260200194505050505060405180910390f35b341561050657600080fd5b61050e6113cb565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200191505060405180910390f35b341561055b57600080fd5b610587600480803573ffffffffffffffffffffffffffffffffffffffff169060200190919050506113f1565b005b341561059457600080fd5b61059c61157c565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200191505060405180910390f35b34156105e957600080fd5b610615600480803573ffffffffffffffffffffffffffffffffffffffff169060200190919050506115a2565b60405180826000191660001916815260200191505060405180910390f35b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b600060056000836000191660001916815260200190815260200160002060009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff161480156106be57506000816000191614155b156107665780600660003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002081600019169055503360056000836000191660001916815260200190815260200160002060006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff1602179055505b50565b60048181548110151561077857fe5b90600052602060002090600302016000915090508060000160009054906101000a900467ffffffffffffffff16908060000160089054906101000a900473ffffffffffffffffffffffffffffffffffffffff16908060010154908060020160009054906101000a900460ff16905084565b6003818154811015156107f857fe5b90600052602060002090016000915090508060000160009054906101000a900467ffffffffffffffff16908060000160089054906101000a900467ffffffffffffffff16908060000160109054906101000a900460ff16905083565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff161415156108af57600080fd5b600260149054906101000a900460ff1615156108ca57600080fd5b6000600260146101000a81548160ff021916908315150217905550565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16148061098f5750600160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b806109e75750600260009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b15156109f257600080fd5b600060056000836000191660001916815260200190815260200160002060009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1614158015610a5957506000816000191614155b15610b03576000600660003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000208160001916905550600060056000836000191660001916815260200190815260200160002060006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff1602179055505b50565b6000600380549050905090565b6000610b1d6115ba565b60008060009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff161480610bc75750600160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b80610c1f5750600260009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b1515610c2a57600080fd5b4267ffffffffffffffff168567ffffffffffffffff16111515610c4c57600080fd5b6060604051908101604052804267ffffffffffffffff1681526020018667ffffffffffffffff1681526020018560ff168152509150600160038054806001018281610c9791906115f3565b9160005260206000209001600085909190915060008201518160000160006101000a81548167ffffffffffffffff021916908367ffffffffffffffff16021790555060208201518160000160086101000a81548167ffffffffffffffff021916908367ffffffffffffffff16021790555060408201518160000160106101000a81548160ff021916908360ff16021790555050500390507fab0cb854bf4985f2a74779a5e848b4080deb126d0833eb6aa3239d5e1e663f568585604051808367ffffffffffffffff1667ffffffffffffffff1681526020018260ff1660ff1681526020019250505060405180910390a1809250505092915050565b60056020528060005260406000206000915054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff161480610e6d5750600160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b80610ec55750600260009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b1515610ed057600080fd5b600073ffffffffffffffffffffffffffffffffffffffff168173ffffffffffffffffffffffffffffffffffffffff1614151515610f0c57600080fd5b80600160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555050565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff161480610ff85750600160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b806110505750600260009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b151561105b57600080fd5b600260149054906101000a900460ff1615151561107757600080fd5b6001600260146101000a81548160ff021916908315150217905550565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff161415156110ef57600080fd5b600073ffffffffffffffffffffffffffffffffffffffff168173ffffffffffffffffffffffffffffffffffffffff161415151561112b57600080fd5b806000806101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555050565b600061117861161f565b6000803373ffffffffffffffffffffffffffffffffffffffff16141580156111a557506000846000191614155b15156111b057600080fd5b6080604051908101604052804267ffffffffffffffff1681526020013373ffffffffffffffffffffffffffffffffffffffff16815260200185600019168152602001600015158152509150600160048054806001018281611211919061166d565b9160005260206000209060030201600085909190915060008201518160000160006101000a81548167ffffffffffffffff021916908367ffffffffffffffff16021790555060208201518160000160086101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff1602179055506040820151816001019060001916905560608201518160020160006101000a81548160ff02191690831515021790555050500390507f76132e572dfc008b139657cf5c9ddbed5df48e5d9eac3df431a8dc6653d6683f428286604051808467ffffffffffffffff1667ffffffffffffffff1681526020018381526020018260001916600019168152602001935050505060405180910390a18092505050919050565b600080600080600060048681548110151561135657fe5b906000526020600020906003020190508060000160009054906101000a900467ffffffffffffffff1694508060000160089054906101000a900473ffffffffffffffffffffffffffffffffffffffff169350806001015492508060020160009054906101000a900460ff169150509193509193565b600160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff1614806114995750600160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b806114f15750600260009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b15156114fc57600080fd5b600073ffffffffffffffffffffffffffffffffffffffff168173ffffffffffffffffffffffffffffffffffffffff161415151561153857600080fd5b80600260006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555050565b600260009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b60066020528060005260406000206000915090505481565b606060405190810160405280600067ffffffffffffffff168152602001600067ffffffffffffffff168152602001600060ff1681525090565b81548183558181151161161a57818360005260206000209182019101611619919061169f565b5b505050565b608060405190810160405280600067ffffffffffffffff168152602001600073ffffffffffffffffffffffffffffffffffffffff168152602001600080191681526020016000151581525090565b81548183558181151161169a576003028160030283600052602060002091820191016116999190611708565b5b505050565b61170591905b8082111561170157600080820160006101000a81549067ffffffffffffffff02191690556000820160086101000a81549067ffffffffffffffff02191690556000820160106101000a81549060ff0219169055506001016116a5565b5090565b90565b61178291905b8082111561177e57600080820160006101000a81549067ffffffffffffffff02191690556000820160086101000a81549073ffffffffffffffffffffffffffffffffffffffff021916905560018201600090556002820160006101000a81549060ff02191690555060030161170e565b5090565b905600a165627a7a7230582045b60942d50b640c8280bdf801c4f39a29899dc07e35ec8172f0526e3f36e0bf0029', 
     gas: '4700000'
   }, function (e, contract){
    console.log(e, contract);
    if (typeof contract.address !== 'undefined') {
         console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
    }
 })
```

Run it in geth
```js
INFO [05-06|19:53:58] Submitted contract creation              fullhash=0x673d80fe4fd42dbd967712fc7179d8e865e94f2acf65fb74abdf7971357a4f56 contract=0xA5F4a43e1E1E128114D92a96e223c210DB7727A5
null [object Object]
INFO [05-06|19:53:58] Commit new mining work                   number=36 txs=1 uncles=0 elapsed=722.116µs
INFO [05-06|19:53:58] Successfully sealed new block            number=36 hash=da05cd…89594d
INFO [05-06|19:53:58] 🔗 block reached canonical chain          number=31 hash=db22c3…5dc4c3
INFO [05-06|19:53:58] 🔨 mined potential block                  number=36 hash=da05cd…89594d
undefined
> INFO [05-06|19:53:58] Commit new mining work                   number=37 txs=0 uncles=0 elapsed=625.441µs
WARN [05-06|19:53:58] Block sealing failed                     err="waiting for transactions"
null [object Object]
Contract mined! address: 0xa5f4a43e1e1e128114d92a96e223c210db7727a5 transactionHash: 0x673d80fe4fd42dbd967712fc7179d8e865e94f2acf65fb74abdf7971357a4f56
> meetupbase
{
  abi: [{
      constant: true,
      inputs: [],
      name: "organiserAddress",
      outputs: [{...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      constant: false,
      inputs: [{...}],
      name: "registerUser",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: true,
      inputs: [{...}],
      name: "users",
      outputs: [{...}, {...}, {...}, {...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      constant: true,
      inputs: [{...}],
      name: "meetups",
      outputs: [{...}, {...}, {...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      constant: false,
      inputs: [],
      name: "unpause",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: false,
      inputs: [{...}],
      name: "deregisterUser",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: true,
      inputs: [],
      name: "getMeetupCount",
      outputs: [{...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      constant: false,
      inputs: [{...}, {...}],
      name: "createMeetup",
      outputs: [{...}],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: true,
      inputs: [{...}],
      name: "userToAddress",
      outputs: [{...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      constant: false,
      inputs: [{...}],
      name: "setAssistant_1",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: false,
      inputs: [],
      name: "pause",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: false,
      inputs: [{...}],
      name: "setOrganiser",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: false,
      inputs: [{...}],
      name: "createUser",
      outputs: [{...}],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: true,
      inputs: [{...}],
      name: "getUser",
      outputs: [{...}, {...}, {...}, {...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      constant: true,
      inputs: [],
      name: "assistantAddress_1",
      outputs: [{...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      constant: false,
      inputs: [{...}],
      name: "setAssistant_2",
      outputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "function"
  }, {
      constant: true,
      inputs: [],
      name: "assistantAddress_2",
      outputs: [{...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      constant: true,
      inputs: [{...}],
      name: "addressToUser",
      outputs: [{...}],
      payable: false,
      stateMutability: "view",
      type: "function"
  }, {
      inputs: [],
      payable: false,
      stateMutability: "nonpayable",
      type: "constructor"
  }, {
      anonymous: false,
      inputs: [{...}, {...}],
      name: "MeeupEventCreated",
      type: "event"
  }, {
      anonymous: false,
      inputs: [{...}, {...}, {...}],
      name: "UserCreated",
      type: "event"
  }],
  address: "0xa5f4a43e1e1e128114d92a96e223c210db7727a5",
  transactionHash: "0x673d80fe4fd42dbd967712fc7179d8e865e94f2acf65fb74abdf7971357a4f56",
  MeeupEventCreated: function(),
  UserCreated: function(),
  addressToUser: function(),
  allEvents: function(),
  assistantAddress_1: function(),
  assistantAddress_2: function(),
  createMeetup: function(),
  createUser: function(),
  deregisterUser: function(),
  getMeetupCount: function(),
  getUser: function(),
  meetups: function(),
  organiserAddress: function(),
  pause: function(),
  registerUser: function(),
  setAssistant_1: function(),
  setAssistant_2: function(),
  setOrganiser: function(),
  unpause: function(),
  userToAddress: function(),
  users: function()
}
```

Create a bunch of accounts, load them with ether
```js
personal.newAccount("1234")
personal.newAccount("1234")
personal.newAccount("1234")
personal.newAccount("1234")
personal.newAccount("1234")

personal.unlockAccount(eth.accounts[1], "1234", 99999)
personal.unlockAccount(eth.accounts[2], "1234", 99999)
personal.unlockAccount(eth.accounts[3], "1234", 99999)
personal.unlockAccount(eth.accounts[4], "1234", 99999)
personal.unlockAccount(eth.accounts[5], "1234", 99999)

eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[1], value: web3.toWei(1234, "ether")})
eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[2], value: web3.toWei(1234, "ether")})
eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[3], value: web3.toWei(1234, "ether")})
eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[4], value: web3.toWei(1234, "ether")})
eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[5], value: web3.toWei(1234, "ether")})
```


```js
> // create users
undefined
> meetupbase.createUser("A", {from: eth.accounts[0], gas:4000000, gasPrice:100})
INFO [05-07|23:02:50] Submitted transaction                    fullhash=0xaea4caf0e96dc6b1c2dcf4c4c0aee4558e9b694f9309428d82aba4177e0d8d9e recipient=0x397ef2909AD828DdCa14ec797C25A0e77A93f811
"0xaea4caf0e96dc6b1c2dcf4c4c0aee4558e9b694f9309428d82aba4177e0d8d9e"
> meetupbase.createUser("B", {from: eth.accounts[1], gas:4000000, gasPrice:100})
INFO [05-07|23:02:50] Commit new mining work                   number=10 txs=1 uncles=0 elapsed=581.296µs
INFO [05-07|23:02:50] Successfully sealed new block            number=10 hash=586b01…446b1c
INFO [05-07|23:02:50] 🔗 block reached canonical chain          number=5  hash=c4ae64…d5c4fb
INFO [05-07|23:02:50] 🔨 mined potential block                  number=10 hash=586b01…446b1c
INFO [05-07|23:02:50] Commit new mining work                   number=11 txs=0 uncles=0 elapsed=436.742µs
WARN [05-07|23:02:50] Block sealing failed                     err="waiting for transactions"
INFO [05-07|23:02:50] Submitted transaction                    fullhash=0x06c24f85df23ce2e3d8127975ce45affa9aeda0f34ba3b487db3b450e9237b6b recipient=0x397ef2909AD828DdCa14ec797C25A0e77A93f811
"0x06c24f85df23ce2e3d8127975ce45affa9aeda0f34ba3b487db3b450e9237b6b"
> meetupbase.createUser("C", {from: eth.accounts[2], gas:4000000, gasPrice:100})
INFO [05-07|23:02:50] Commit new mining work                   number=11 txs=1 uncles=0 elapsed=1.541ms
INFO [05-07|23:02:50] Successfully sealed new block            number=11 hash=08320b…949bd2
INFO [05-07|23:02:50] 🔗 block reached canonical chain          number=6  hash=9baebd…1af760
INFO [05-07|23:02:50] 🔨 mined potential block                  number=11 hash=08320b…949bd2
INFO [05-07|23:02:50] Commit new mining work                   number=12 txs=0 uncles=0 elapsed=516.511µs
WARN [05-07|23:02:50] Block sealing failed                     err="waiting for transactions"
INFO [05-07|23:02:50] Submitted transaction                    fullhash=0xe4ba1cd11289f1d2ec2b55a700f936e6a2b5ad8ea947a7cf9d1867c836834c8a recipient=0x397ef2909AD828DdCa14ec797C25A0e77A93f811
"0xe4ba1cd11289f1d2ec2b55a700f936e6a2b5ad8ea947a7cf9d1867c836834c8a"
> meetupbase.createUser("D", {from: eth.accounts[3], gas:4000000, gasPrice:100})
INFO [05-07|23:02:50] Commit new mining work                   number=12 txs=1 uncles=0 elapsed=580.293µs
INFO [05-07|23:02:50] Successfully sealed new block            number=12 hash=80b592…4b276a
INFO [05-07|23:02:50] 🔗 block reached canonical chain          number=7  hash=9c186e…6eaf71
INFO [05-07|23:02:50] 🔨 mined potential block                  number=12 hash=80b592…4b276a
INFO [05-07|23:02:50] Commit new mining work                   number=13 txs=0 uncles=0 elapsed=504.743µs
WARN [05-07|23:02:50] Block sealing failed                     err="waiting for transactions"
INFO [05-07|23:02:50] Submitted transaction                    fullhash=0xcd1a09fdda98934372b8a7dc2c4e6f638102a71eac019a9ff538d5c04e430004 recipient=0x397ef2909AD828DdCa14ec797C25A0e77A93f811
"0xcd1a09fdda98934372b8a7dc2c4e6f638102a71eac019a9ff538d5c04e430004"
> meetupbase.createUser("E", {from: eth.accounts[4], gas:4000000, gasPrice:100})
INFO [05-07|23:02:50] Commit new mining work                   number=13 txs=1 uncles=0 elapsed=663.977µs
INFO [05-07|23:02:50] Successfully sealed new block            number=13 hash=174ce9…87d4fd
INFO [05-07|23:02:50] 🔗 block reached canonical chain          number=8  hash=fe60d4…205d79
INFO [05-07|23:02:50] 🔨 mined potential block                  number=13 hash=174ce9…87d4fd
INFO [05-07|23:02:50] Commit new mining work                   number=14 txs=0 uncles=0 elapsed=451.263µs
WARN [05-07|23:02:50] Block sealing failed                     err="waiting for transactions"
INFO [05-07|23:02:50] Submitted transaction                    fullhash=0x876d9c0992a77cd232eb6ee1aa91a22f482180d513bc4db21921e8c75a481a27 recipient=0x397ef2909AD828DdCa14ec797C25A0e77A93f811
"0x876d9c0992a77cd232eb6ee1aa91a22f482180d513bc4db21921e8c75a481a27"
> 
> 
> // Define utility functions
INFO [05-07|23:02:50] Commit new mining work                   number=14 txs=1 uncles=0 elapsed=594.551µs
INFO [05-07|23:02:50] Successfully sealed new block            number=14 hash=7c8aea…d587d5
INFO [05-07|23:02:50] 🔗 block reached canonical chain          number=9  hash=88e0e6…4d7b8d
INFO [05-07|23:02:50] 🔨 mined potential block                  number=14 hash=7c8aea…d587d5
INFO [05-07|23:02:50] Commit new mining work                   number=15 txs=0 uncles=0 elapsed=417.895µs
WARN [05-07|23:02:50] Block sealing failed                     err="waiting for transactions"
undefined
> // timestamp to string
undefined
> function timestampToStr(timestamp) {  
...   timestamp1 = new Date(timestamp*1000);
...   dateStr = timestamp1.toLocaleString();
...   return dateStr;
... }
undefined
> 
> date = 1525696722;
1525696722
> timestampToStr(date);
"2018-05-07 22:38:42"
> 
> // string to timestamp
undefined
> function strToTimestamp(str) {  
...   return new Date(str).getTime() / 1000;
... }
undefined
> 
> dateTimeStr = "Mon, 07 May 2018 22:38:42 AEST";
"Mon, 07 May 2018 22:38:42 AEST"
> strToTimestamp(dateTimeStr);
1525696722
> 
> 
> 
> for (i = 0; i < 5; i++) { 
...   console.log(i)
...   console.log("Name: "+web3.toAscii(meetupbase.users(i)[2])+
......             " Creation time: " + timestampToStr(meetupbase.users(i)[0])  +
......             " Address: " + meetupbase.users(i)[1])
... }
0
Name: A Creation time: 2018-05-07 23:02:50 Address: 0x2509cdf85564c10c1b46a8abf5859767ab8f0185
1
Name: B Creation time: 2018-05-07 23:02:50 Address: 0xa324ed37193858da34b29e60c06293848baf0c7d
2
Name: C Creation time: 2018-05-07 23:02:50 Address: 0xd85322f6b4eca6abf434d5fc4601430128083eed
3
Name: D Creation time: 2018-05-07 23:02:50 Address: 0x18cdc9beb69c7a7dfe523b903f7aaa8ae4d6cf58
4
Name: E Creation time: 2018-05-07 23:02:50 Address: 0xeaabd6190ad90a7412690c661ded855c1a58e17f
undefined
> 
> dateTimeStr = "Tue, 08 May 2018 22:38:42 AEST";
"Tue, 08 May 2018 22:38:42 AEST"
> strToTimestamp(dateTimeStr);
1525783122
> 
> 
> // Not working yet
undefined
> meetupbase.getMeetupCount()
0
> meetupbase.createMeetup(strToTimestamp(dateTimeStr), 100, {from: eth.accounts[0], gas: 4000000, gasPrice:100})
INFO [05-07|23:02:51] Submitted transaction                    fullhash=0x1ee853cd7a5fa6e7f00927e15d10dab1cdb3b2e277253f20c7c0772c3ac15fb3 recipient=0x397ef2909AD828DdCa14ec797C25A0e77A93f811
"0x1ee853cd7a5fa6e7f00927e15d10dab1cdb3b2e277253f20c7c0772c3ac15fb3"
> meetupbase.getMeetupCount()
INFO [05-07|23:02:51] Commit new mining work                   number=15 txs=1 uncles=0 elapsed=699.016µs
INFO [05-07|23:02:51] Successfully sealed new block            number=15 hash=be926c…b231d1
INFO [05-07|23:02:51] 🔗 block reached canonical chain          number=10 hash=586b01…446b1c
INFO [05-07|23:02:51] 🔨 mined potential block                  number=15 hash=be926c…b231d1
INFO [05-07|23:02:51] Commit new mining work                   number=16 txs=0 uncles=0 elapsed=430.909µs
WARN [05-07|23:02:51] Block sealing failed                     err="waiting for transactions"
1
> 
> 
> meetupbase.meetups(0)
[1525698171, 1525783122, 100]

```
