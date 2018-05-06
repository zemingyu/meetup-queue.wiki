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
     data: '0x60606040526002805460a060020a60ff0219169055341561001f57600080fd5b60008054600160a060020a033316600160a060020a0319918216811790925560018054821683179055600280549091169091179055610ced806100636000396000f3006060604052600436106100fb5763ffffffff7c010000000000000000000000000000000000000000000000000000000060003504166304e3c9b881146101005780632dc032591461012f578063365b98b21461014757806337026ae11461019c5780633f4ba83a146101e757806347546970146101fa578063539f7fb7146102105780635fc0aca2146102355780636c88beeb1461025b57806377bdfc57146102715780638456cb59146102905780638c4b0e7e146102a3578063abf7bfd8146102c2578063b0467deb146102d8578063c8ded43e146102ee578063d923192714610301578063d92a174514610320578063edf5388614610333575b600080fd5b341561010b57600080fd5b610113610352565b604051600160a060020a03909116815260200160405180910390f35b341561013a57600080fd5b610145600435610361565b005b341561015257600080fd5b61015d6004356103d4565b60405167ffffffffffffffff9094168452600160a060020a03909216602084015260408084019190915290151560608301526080909101905180910390f35b34156101a757600080fd5b6101b260043561042a565b60405167ffffffffffffffff938416815291909216602082015260ff9091166040808301919091526060909101905180910390f35b34156101f257600080fd5b61014561047a565b341561020557600080fd5b6101456004356104de565b341561021b57600080fd5b61022361059a565b60405190815260200160405180910390f35b341561024057600080fd5b61022367ffffffffffffffff6004351660ff602435166105a1565b341561026657600080fd5b61011360043561074f565b341561027c57600080fd5b610145600160a060020a036004351661076a565b341561029b57600080fd5b6101456107fd565b34156102ae57600080fd5b610145600160a060020a03600435166108ab565b34156102cd57600080fd5b61022360043561090a565b34156102e357600080fd5b61015d600435610a79565b34156102f957600080fd5b610113610ae1565b341561030c57600080fd5b610145600160a060020a0360043516610af0565b341561032b57600080fd5b610113610b83565b341561033e57600080fd5b610223600160a060020a0360043516610b92565b600054600160a060020a031681565b600081815260056020526040902054600160a060020a031615801561038557508015155b156103d157600160a060020a033316600081815260066020908152604080832085905584835260059091529020805473ffffffffffffffffffffffffffffffffffffffff191690911790555b50565b60048054829081106103e257fe5b600091825260209091206003909102018054600182015460029092015467ffffffffffffffff8216935068010000000000000000909104600160a060020a0316919060ff1684565b600380548290811061043857fe5b60009182526020909120015467ffffffffffffffff80821692506801000000000000000082041690700100000000000000000000000000000000900460ff1683565b60005433600160a060020a0390811691161461049557600080fd5b60025474010000000000000000000000000000000000000000900460ff1615156104be57600080fd5b6002805474ff000000000000000000000000000000000000000019169055565b60005433600160a060020a0390811691161480610509575060015433600160a060020a039081169116145b80610522575060025433600160a060020a039081169116145b151561052d57600080fd5b600081815260056020526040902054600160a060020a03161580159061055257508015155b156103d15733600160a060020a031660009081526006602090815260408083208390559282526005905220805473ffffffffffffffffffffffffffffffffffffffff19169055565b6003545b90565b60006105ab610ba4565b6000805433600160a060020a03908116911614806105d7575060015433600160a060020a039081169116145b806105f0575060025433600160a060020a039081169116145b15156105fb57600080fd5b67ffffffffffffffff4281169086161161061457600080fd5b6060604051908101604052804267ffffffffffffffff1681526020018667ffffffffffffffff1681526020018560ff16815250915060016003805480600101828161065f9190610bc4565b600092835260209092208591018151815467ffffffffffffffff191667ffffffffffffffff919091161781556020820151815467ffffffffffffffff9190911668010000000000000000026fffffffffffffffff0000000000000000199091161781556040820151815460ff919091167001000000000000000000000000000000000270ff0000000000000000000000000000000019909116179055500390507fab0cb854bf4985f2a74779a5e848b4080deb126d0833eb6aa3239d5e1e663f56858560405167ffffffffffffffff909216825260ff1660208201526040908101905180910390a1949350505050565b600560205260009081526040902054600160a060020a031681565b60005433600160a060020a0390811691161480610795575060015433600160a060020a039081169116145b806107ae575060025433600160a060020a039081169116145b15156107b957600080fd5b600160a060020a03811615156107ce57600080fd5b6001805473ffffffffffffffffffffffffffffffffffffffff1916600160a060020a0392909216919091179055565b60005433600160a060020a0390811691161480610828575060015433600160a060020a039081169116145b80610841575060025433600160a060020a039081169116145b151561084c57600080fd5b60025474010000000000000000000000000000000000000000900460ff161561087457600080fd5b6002805474ff0000000000000000000000000000000000000000191674010000000000000000000000000000000000000000179055565b60005433600160a060020a039081169116146108c657600080fd5b600160a060020a03811615156108db57600080fd5b6000805473ffffffffffffffffffffffffffffffffffffffff1916600160a060020a0392909216919091179055565b6000610914610bed565b6000600160a060020a0333161580159061092d57508315155b151561093857600080fd5b6080604051908101604090815267ffffffffffffffff42168252600160a060020a0333166020830152810185905260006060820152600480549193506001918083016109848382610c14565b600092835260209092208591600302018151815467ffffffffffffffff191667ffffffffffffffff9190911617815560208201518154600160a060020a039190911668010000000000000000027fffffffff0000000000000000000000000000000000000000ffffffffffffffff909116178155604082015160018201556060820151600291909101805460ff1916911515919091179055500390507f76132e572dfc008b139657cf5c9ddbed5df48e5d9eac3df431a8dc6653d6683f42828660405167ffffffffffffffff909316835260208301919091526040808301919091526060909101905180910390a19392505050565b6000806000806000600486815481101515610a9057fe5b600091825260209091206003909102018054600182015460029092015467ffffffffffffffff82169968010000000000000000909204600160a060020a0316985091965060ff909116945092505050565b600154600160a060020a031681565b60005433600160a060020a0390811691161480610b1b575060015433600160a060020a039081169116145b80610b34575060025433600160a060020a039081169116145b1515610b3f57600080fd5b600160a060020a0381161515610b5457600080fd5b6002805473ffffffffffffffffffffffffffffffffffffffff1916600160a060020a0392909216919091179055565b600254600160a060020a031681565b60066020526000908152604090205481565b606060405190810160409081526000808352602083018190529082015290565b815481835581811511610be857600083815260209020610be8918101908301610c40565b505050565b60806040519081016040908152600080835260208301819052908201819052606082015290565b815481835581811511610be857600302816003028360005260206000209182019101610be89190610c72565b61059e91905b80821115610c6e57805470ffffffffffffffffffffffffffffffffff19168155600101610c46565b5090565b61059e91905b80821115610c6e5780547fffffffff000000000000000000000000000000000000000000000000000000001681556000600182015560028101805460ff19169055600301610c785600a165627a7a72305820c5ec1c60e7a97576fd9e4f0d7f64bdf76233b09272337ca876ce91d62351a82a0029', 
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
```js
> meetupbase.createUser("0x41", {from: eth.accounts[0]})
INFO [05-06|19:57:07] Submitted transaction                    fullhash=0x2efa2db1ec91ed8fa32664cd3d47ee9e9a3ee637a1d064f8f9fd926ca744e2a8 recipient=0xA5F4a43e1E1E128114D92a96e223c210DB7727A5
"0x2efa2db1ec91ed8fa32664cd3d47ee9e9a3ee637a1d064f8f9fd926ca744e2a8"
> INFO [05-06|19:57:07] Commit new mining work                   number=37 txs=1 uncles=0 elapsed=530.001µs
INFO [05-06|19:57:07] Successfully sealed new block            number=37 hash=ef8c38…be9fa4
INFO [05-06|19:57:07] 🔗 block reached canonical chain          number=32 hash=8450f2…c37d4f
INFO [05-06|19:57:07] 🔨 mined potential block                  number=37 hash=ef8c38…be9fa4
INFO [05-06|19:57:07] Commit new mining work                   number=38 txs=0 uncles=0 elapsed=501.282µs
WARN [05-06|19:57:07] Block sealing failed                     err="waiting for transactions"
> meetupbase.getUser(0)
[0, "0x", "0x", false]
```