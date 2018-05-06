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


    /*** DATA TYPES ***/

    struct Meetup {
        // The timestamp from the block when the meetup event is created.
        uint64 createTime;

        // The timestamp from the block when the meetup event is scheduled to start.
        uint64 startTime;

        // Capacity of the meeting.
        uint8 maxCapacity;

        // User ID of the presenters.
        uint256[] presenters;

        // User ID of people who register for the event.
        // Only the top maxCapacity people will be able to enter.
        // The rest will be on the waiting list.
        uint256[] registrationList;

        bytes32[] registeredUserNames;
    }

    struct User {
        uint64 userCreateTime;
        address userAddress;
        bytes32 userName;
        uint256 userPoints;
        bool hasDeregistered;                
    }

    /*** STORAGE ***/

    /// @dev An array containing the Meetup struct for all Meetups in existence. 
    Meetup[] public meetups;

    User[] public users;

    /// @dev A mapping from user address to points
    mapping (address => uint256) public addressToPoints;

    // Here we store the names. Make it public to automatically generate an
    // accessor function named 'users' that takes a fixed-length string as argument.
    mapping (bytes32 => address) public userToAddress;
    mapping (address => bytes32) public addressToUser;

    /// @dev An array containing food options
    bytes32[] public foodOptions;
    // Mapping from food name to number of votes
    mapping (bytes32 => uint8) public foodToVotes;




    // Initialise contract with the owner taking all three roles
    // These can later be transferred to the right person
    function MeetupBase() public {
        organiserAddress = msg.sender;
        assistantAddress_1 = msg.sender;
        assistantAddress_2 = msg.sender;
        foodOptions = [bytes32("nothing"), "pizza", "sushi", "salad", "burito", "subway"];
    }


    function createUser(bytes32 _userName) public returns (uint256) {
        require(msg.sender != 0 && _userName != "");

        User memory _user = User({
            userCreateTime: uint64(now),
            userAddress: msg.sender,
            userName: _userName,
            userPoints: 100,
            hasDeregistered: false  
        });

        uint256 userId = users.push(_user) - 1 ;
        UserCreated(uint64(now), userId, _userName);
        return userId;
    }

    function deregisterUser(uint256 _id) public returns (bool) {
        require(users[_id].userAddress == msg.sender);        
        users[_id].hasDeregistered = true;
    }

    /// @notice Returns all the relevant information about a specific user.
    /// @param _id The ID of the user of interest.
    function getUser(uint256 _id)
        public
        view
        returns (
        uint64 userCreateTime,
        address userAddress,
        bytes32 userName,
        uint256 userPoints,
        bool hasDeregistered
    ) {
        User storage user = users[_id];
        
        userCreateTime = user.userCreateTime;
        userAddress = user.userAddress;
        userName = user.userName;
        userPoints = user.userPoints;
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
            addressToPoints[msg.sender] = 100;
        }
    }

    // // Deregister the provided name with the caller address.
    // // Only user him/herself or assistants can deregister a user
    // function deregisterUser(bytes32 name) public onlyAssistant {        
    //     // require(
    //     //     msg.sender == users[name] ||
    //     //     msg.sender == organiserAddress ||
    //     //     msg.sender == assistantAddress_1 ||
    //     //     msg.sender == assistantAddress_2
    //     // );
    //     if(userToAddress[name] != 0 && name != ""){
    //         addressToUser[msg.sender] = "";
    //         userToAddress[name] = 0x0;
    //     }
    // }

    function addFoodOption(bytes32 _food) public onlyAssistant {
        require(_food != '');

        // Can't add the same food twice
        for (uint i = 0; i < foodOptions.length; i++) {
            if (foodOptions[i] == _food) {
                revert();
            }
        }

        foodOptions.push(_food);
    }

    function removeFoodOption(bytes32 _food) public onlyAssistant {
        require(_food != '' && _food != 'nothing');

        // Has to be in the food option list to be removed
        bool isListedFood = false;
        for (uint i = 0; i < foodOptions.length; i++) {
            if (foodOptions[i] == _food) {
                isListedFood = true;

                // can't remove the food option if there's only one option left!
                if (foodOptions.length > 1) {
                    // shift the last entry to the deleted entry
                    foodOptions[i] = foodOptions[foodOptions.length-1];                    

                    // delete the last entry
                    delete(foodOptions[foodOptions.length-1]);                    

                    // update length
                    foodOptions.length--;                    
                }                
            }
        }      
        require(isListedFood);
    }

    /// @dev Computes the winning food option taking all
    /// previous votes into account.
    function getWinningFood() public view
            returns (bytes32 winningFood_)
    {
        uint winningVoteCount = 0;
        for (uint p = 0; p < foodOptions.length; p++) {
            if (foodOptions[p] != "nothing" &&
                foodToVotes[foodOptions[p]] > winningVoteCount) {
                winningVoteCount = foodToVotes[foodOptions[p]];
                winningFood_ = foodOptions[p];
            }
        }
    }

    /// @dev Clear food votes in preparation for the next round of voting    
    function clearFoodVotes() public onlyAssistant             
    {        
        for (uint p = 0; p < foodOptions.length; p++) {
            foodToVotes[foodOptions[p]] = 0;            
        }
    }

    // @param _timeUntilMeetup Time until the scheduled meeting start time
    // @param _maxCapacity Maximum capacity of the meeting.
    // @param _presenters Addresses of presenters.
    // @param _food food voted by the creator
    function createMeetup (            
        uint64 _startTime,        
        uint8 _maxCapacity,       
        uint256[] _presenters,
        bytes32 _food
    )
        public
        onlyAssistant() 
        returns (uint256)
    {
        // Check if the food option is valid
        bool isValidFood = false;
        require(_food != '');
        for (uint j = 0; j < foodOptions.length; j++) {
            if (foodOptions[j] == _food) {
                isValidFood = true;
            }
        }
        require(isValidFood);

        foodToVotes[_food] += 1;


        // Can't create a meetup in the past
        require(uint64(_startTime) > uint64(now));

        // Must have at least 1 extra spot
        require(_maxCapacity > _presenters.length);

        uint256[] memory _registrationList = _presenters;
        bytes32[] memory _registeredUserNames = new bytes32[](_presenters.length);

        // Map address to names
        for (uint i = 0; i < _presenters.length; i++) {
            // _registeredUserNames[i] = addressToUser[_presenters[i]];
            _registeredUserNames[i] = users[_presenters[i]].userName;
        }        

        
        Meetup memory _meetup = Meetup({            
            createTime: uint64(now),
            startTime: uint64(_startTime),
            maxCapacity: _maxCapacity,
            presenters: _presenters,
            registrationList: _registrationList,
            registeredUserNames: _registeredUserNames            
        });

        uint256 newMeetupId = meetups.push(_meetup) - 1 ;

        // emit the meetup event creation event
        MeeupEventCreated(_startTime, _maxCapacity);

        return newMeetupId;
    }


	function getPresenters(uint i) public view returns (uint256[]){
		return meetups[i].presenters;
	}

    function getRegistrationList(uint i) public view returns (uint256[]){
        return meetups[i].registrationList;
    }

    function getRegisteredUserNames(uint i) public view returns (bytes32[]){
        return meetups[i].registeredUserNames;
    }

    function getFoodOptionCount() public view returns (uint256) {
        return foodOptions.length;
    }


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
    
    function joinNextMeetup(bytes32 _food)
        public                
        // returns (bool)
    {
        // require(userToAddress[_userName] == msg.sender);
        // require(userToAddress[_userName] != address(0));        
        // require(addressToUser[msg.sender] > 0);        
        uint256 _userId = getUserId();

        // Check if the food option is valid
        bool isValidFood = false;
        require(_food != '');
        for (uint j = 0; j < foodOptions.length; j++) {
            if (foodOptions[j] == _food) {
                isValidFood = true;
            }
        }
        require(isValidFood);

        foodToVotes[_food] += 1;

        uint256 _meetupId = meetups.length - 1;
        Meetup storage _meetup = meetups[_meetupId];

        // Can't join a meetup that has already started.
        require(now < _meetup.startTime);        

        // Can't join twice
        for (uint i = 0; i < _meetup.registrationList.length; i++) {
            if (_meetup.registrationList[i] == _userId) {
                revert();
            }
        }      

        // bytes32 _userName = addressToUser[msg.sender];
        bytes32 _userName = users[_userId].userName;
        _meetup.registrationList.push(_userId);
        _meetup.registeredUserNames.push(_userName);

        // deduct deposit
        // addressToPoints[msg.sender] = addressToPoints[msg.sender] - 50;

    }

    function leaveNextMeetup ()
        public           
        // returns (bool)
    {
        // Can't leave a meetup that has already started.
        require(now < _meetup.startTime);        

        // Have to be a registered user
        // require(addressToUser[msg.sender] > 0);        
        uint256 _userId = getUserId();

        uint256 _meetupId = meetups.length - 1;
        Meetup storage _meetup = meetups[_meetupId];

        // Have to be registered to leave
        bool hasJoined = false;
        for (uint i = 0; i < _meetup.registrationList.length; i++) {
            if (_meetup.registrationList[i] == _userId) {
                hasJoined = true;

                // can't leave the meetup if there's only one person!
                if (_meetup.registrationList.length > 1) {
                    // shift the last entry to the deleted entry
                    _meetup.registrationList[i] = _meetup.registrationList[_meetup.registrationList.length-1];
                    _meetup.registeredUserNames[i] = _meetup.registeredUserNames[_meetup.registrationList.length-1];

                    // delete the last entry
                    delete(_meetup.registrationList[_meetup.registrationList.length-1]);
                    delete(_meetup.registeredUserNames[_meetup.registrationList.length-1]);

                    // update length
                    _meetup.registrationList.length--;
                    _meetup.registeredUserNames.length--;
                }                
            }
        }      
        require(hasJoined);
    }

    function getMeetupCount () public view returns (uint256) {
        return meetups.length;
    }
  

}
```

Paste this into Remix

Go to settings => General settings => enable optimization

Compile => Meetupbase => details => WEB3DEPLOY

```js
var meetupbaseContract = web3.eth.contract([{"constant":true,"inputs":[],"name":"organiserAddress","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"getWinningFood","outputs":[{"name":"winningFood_","type":"bytes32"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"","type":"address"}],"name":"addressToPoints","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"name","type":"bytes32"}],"name":"registerUser","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"uint256"}],"name":"users","outputs":[{"name":"userCreateTime","type":"uint64"},{"name":"userAddress","type":"address"},{"name":"userName","type":"bytes32"},{"name":"userPoints","type":"uint256"},{"name":"hasDeregistered","type":"bool"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"","type":"uint256"}],"name":"meetups","outputs":[{"name":"createTime","type":"uint64"},{"name":"startTime","type":"uint64"},{"name":"maxCapacity","type":"uint8"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"unpause","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"i","type":"uint256"}],"name":"getRegistrationList","outputs":[{"name":"","type":"uint256[]"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"clearFoodVotes","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_id","type":"uint256"}],"name":"deregisterUser","outputs":[{"name":"","type":"bool"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"getMeetupCount","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_food","type":"bytes32"}],"name":"joinNextMeetup","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"i","type":"uint256"}],"name":"getRegisteredUserNames","outputs":[{"name":"","type":"bytes32[]"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"getFoodOptionCount","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"","type":"bytes32"}],"name":"userToAddress","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_newAssistant","type":"address"}],"name":"setAssistant_1","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"i","type":"uint256"}],"name":"getPresenters","outputs":[{"name":"","type":"uint256[]"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"pause","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_startTime","type":"uint64"},{"name":"_maxCapacity","type":"uint8"},{"name":"_presenters","type":"uint256[]"},{"name":"_food","type":"bytes32"}],"name":"createMeetup","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_newOrganiser","type":"address"}],"name":"setOrganiser","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"uint256"}],"name":"foodOptions","outputs":[{"name":"","type":"bytes32"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_userName","type":"bytes32"}],"name":"createUser","outputs":[{"name":"","type":"uint256"}],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"_id","type":"uint256"}],"name":"getUser","outputs":[{"name":"userCreateTime","type":"uint64"},{"name":"userAddress","type":"address"},{"name":"userName","type":"bytes32"},{"name":"userPoints","type":"uint256"},{"name":"hasDeregistered","type":"bool"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[{"name":"","type":"bytes32"}],"name":"foodToVotes","outputs":[{"name":"","type":"uint8"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":true,"inputs":[],"name":"assistantAddress_1","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_food","type":"bytes32"}],"name":"removeFoodOption","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":false,"inputs":[{"name":"_newAssistant","type":"address"}],"name":"setAssistant_2","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"assistantAddress_2","outputs":[{"name":"","type":"address"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[],"name":"leaveNextMeetup","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[{"name":"","type":"address"}],"name":"addressToUser","outputs":[{"name":"","type":"bytes32"}],"payable":false,"stateMutability":"view","type":"function"},{"constant":false,"inputs":[{"name":"_food","type":"bytes32"}],"name":"addFoodOption","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"inputs":[],"payable":false,"stateMutability":"nonpayable","type":"constructor"},{"anonymous":false,"inputs":[{"indexed":false,"name":"startTime","type":"uint64"},{"indexed":false,"name":"maxCapacity","type":"uint8"}],"name":"MeeupEventCreated","type":"event"},{"anonymous":false,"inputs":[{"indexed":false,"name":"userCreateTime","type":"uint64"},{"indexed":false,"name":"userId","type":"uint256"},{"indexed":false,"name":"userName","type":"bytes32"}],"name":"UserCreated","type":"event"}]);
var meetupbase = meetupbaseContract.new(
   {
     from: web3.eth.accounts[0], 
     data: '0x60606040526002805460a060020a60ff021916905534156200002057600080fd5b60008054600160a060020a033316600160a060020a031991821681179092556001805482168317905560028054909116909117905560c060405190810160409081527f6e6f7468696e670000000000000000000000000000000000000000000000000082527f70697a7a6100000000000000000000000000000000000000000000000000000060208301527f7375736869000000000000000000000000000000000000000000000000000000908201527f73616c616400000000000000000000000000000000000000000000000000000060608201527f62757269746f000000000000000000000000000000000000000000000000000060808201527f737562776179000000000000000000000000000000000000000000000000000060a08201526200015290600890600662000159565b50620001cb565b82805482825590600052602060002090810192821562000199579160200282015b828111156200019957825182556020909201916001909101906200017a565b50620001a7929150620001ab565b5090565b620001c891905b80821115620001a75760008155600101620001b2565b90565b611b9f80620001db6000396000f30060606040526004361061018a5763ffffffff7c010000000000000000000000000000000000000000000000000000000060003504166304e3c9b8811461018f5780630e71ff88146101be578063131b745e146101e35780632dc0325914610202578063365b98b21461021a57806337026ae1146102745780633f4ba83a146102bf578063430f1915146102d257806350dc5a2d1461033b578063516a55741461034e578063539f7fb71461037857806353a81dcc1461038b5780635bf79001146103a15780636160b3b3146103b75780636c88beeb146103ca57806377bdfc57146103e057806379c685e2146103ff5780638456cb59146104155780638a7d6d1a146104285780638c4b0e7e14610491578063a3c6217b146104b0578063abf7bfd8146104c6578063b0467deb146104dc578063b3eea66a146104f2578063c8ded43e1461051e578063d339b36d14610531578063d923192714610547578063d92a174514610566578063e3ccbc5914610579578063edf538861461058c578063f9aa4d08146105ab575b600080fd5b341561019a57600080fd5b6101a26105c1565b604051600160a060020a03909116815260200160405180910390f35b34156101c957600080fd5b6101d16105d0565b60405190815260200160405180910390f35b34156101ee57600080fd5b6101d1600160a060020a03600435166106be565b341561020d57600080fd5b6102186004356106d0565b005b341561022557600080fd5b61023060043561074e565b60405167ffffffffffffffff9095168552600160a060020a0390931660208501526040808501929092526060840152901515608083015260a0909101905180910390f35b341561027f57600080fd5b61028a6004356107aa565b60405167ffffffffffffffff938416815291909216602082015260ff9091166040808301919091526060909101905180910390f35b34156102ca57600080fd5b6102186107ff565b34156102dd57600080fd5b6102e8600435610863565b60405160208082528190810183818151815260200191508051906020019060200280838360005b8381101561032757808201518382015260200161030f565b505050509050019250505060405180910390f35b341561034657600080fd5b6102186108e0565b341561035957600080fd5b610364600435610989565b604051901515815260200160405180910390f35b341561038357600080fd5b6101d1610a0c565b341561039657600080fd5b610218600435610a13565b34156103ac57600080fd5b6102e8600435610ba9565b34156103c257600080fd5b6101d1610c26565b34156103d557600080fd5b6101a2600435610c2c565b34156103eb57600080fd5b610218600160a060020a0360043516610c47565b341561040a57600080fd5b6102e8600435610cda565b341561042057600080fd5b610218610d55565b341561043357600080fd5b6101d16004803567ffffffffffffffff16906024803560ff16919060649060443590810190830135806020808202016040519081016040528093929190818152602001838360200280828437509496505093359350610e0392505050565b341561049c57600080fd5b610218600160a060020a036004351661114c565b34156104bb57600080fd5b6101d16004356111ab565b34156104d157600080fd5b6101d16004356111ca565b34156104e757600080fd5b61023060043561134a565b34156104fd57600080fd5b6105086004356113bb565b60405160ff909116815260200160405180910390f35b341561052957600080fd5b6101a26113d0565b341561053c57600080fd5b6102186004356113df565b341561055257600080fd5b610218600160a060020a0360043516611532565b341561057157600080fd5b6101a26115c5565b341561058457600080fd5b6102186115d4565b341561059757600080fd5b6101d1600160a060020a0360043516611788565b34156105b657600080fd5b61021860043561179a565b600054600160a060020a031681565b600080805b6008548110156106b95760088054829081106105ed57fe5b6000918252602090912001547f6e6f7468696e6700000000000000000000000000000000000000000000000000148015906106585750816009600060088481548110151561063757fe5b6000918252602080832090910154835282019290925260400190205460ff16115b156106b1576009600060088381548110151561067057fe5b600091825260208083209091015483528201929092526040019020546008805460ff909216935090829081106106a257fe5b90600052602060002090015492505b6001016105d5565b505090565b60056020526000908152604090205481565b600081815260066020526040902054600160a060020a03161580156106f457508015155b1561074b57600160a060020a033316600081815260076020908152604080832085905584835260068252808320805473ffffffffffffffffffffffffffffffffffffffff1916851790559282526005905220606490555b50565b600480548290811061075c57fe5b6000918252602090912060049091020180546001820154600283015460039093015467ffffffffffffffff8316945068010000000000000000909204600160a060020a031692909160ff1685565b60038054829081106107b857fe5b600091825260209091206004909102015467ffffffffffffffff80821692506801000000000000000082041690700100000000000000000000000000000000900460ff1683565b60005433600160a060020a0390811691161461081a57600080fd5b60025474010000000000000000000000000000000000000000900460ff16151561084357600080fd5b6002805474ff000000000000000000000000000000000000000019169055565b61086b6118ff565b600380548390811061087957fe5b90600052602060002090600402016002018054806020026020016040519081016040528092919081815260200182805480156108d457602002820191906000526020600020905b8154815260200190600101908083116108c0575b50505050509050919050565b6000805433600160a060020a039081169116148061090c575060015433600160a060020a039081169116145b80610925575060025433600160a060020a039081169116145b151561093057600080fd5b5060005b60085481101561074b5760006009600060088481548110151561095357fe5b60009182526020808320919091015483528201929092526040019020805460ff191660ff92909216919091179055600101610934565b600033600160a060020a03166004838154811015156109a457fe5b6000918252602090912060049091020154680100000000000000009004600160a060020a0316146109d457600080fd5b60016004838154811015156109e557fe5b60009182526020909120600490910201600301805460ff1916911515919091179055919050565b6003545b90565b6000806000806000806000610a26611859565b965060009550871515610a3857600080fd5b600094505b600854851015610a7a576008805489919087908110610a5857fe5b6000918252602090912001541415610a6f57600195505b600190940193610a3d565b851515610a8657600080fd5b6000888152600960205260409020805460ff8082166001011660ff19909116179055600380546000198101955085908110610abd57fe5b60009182526020909120600490910201805490935068010000000000000000900467ffffffffffffffff164210610af357600080fd5b600091505b6002830154821015610b3857868360020183815481101515610b1657fe5b9060005260206000209001541415610b2d57600080fd5b600190910190610af8565b6004805488908110610b4657fe5b9060005260206000209060040201600101549050826002018054806001018281610b709190611911565b50600091825260209091200187905560038301805460018101610b938382611911565b5060009182526020909120015550505050505050565b610bb16118ff565b6003805483908110610bbf57fe5b90600052602060002090600402016003018054806020026020016040519081016040528092919081815260200182805480156108d457602002820191906000526020600020905b81548152600190910190602001808311610c065750505050509050919050565b60085490565b600660205260009081526040902054600160a060020a031681565b60005433600160a060020a0390811691161480610c72575060015433600160a060020a039081169116145b80610c8b575060025433600160a060020a039081169116145b1515610c9657600080fd5b600160a060020a0381161515610cab57600080fd5b6001805473ffffffffffffffffffffffffffffffffffffffff1916600160a060020a0392909216919091179055565b610ce26118ff565b6003805483908110610cf057fe5b90600052602060002090600402016001018054806020026020016040519081016040528092919081815260200182805480156108d457602002820191906000526020600020908154815260200190600101908083116108c05750505050509050919050565b60005433600160a060020a0390811691161480610d80575060015433600160a060020a039081169116145b80610d99575060025433600160a060020a039081169116145b1515610da457600080fd5b60025474010000000000000000000000000000000000000000900460ff1615610dcc57600080fd5b6002805474ff0000000000000000000000000000000000000000191674010000000000000000000000000000000000000000179055565b6000806000610e106118ff565b610e186118ff565b6000610e22611935565b6000805433600160a060020a0390811691161480610e4e575060015433600160a060020a039081169116145b80610e67575060025433600160a060020a039081169116145b1515610e7257600080fd5b60009650881515610e8257600080fd5b600095505b600854861015610ec457600880548a919088908110610ea257fe5b6000918252602090912001541415610eb957600196505b600190950194610e87565b861515610ed057600080fd5b6000898152600960205260409020805460ff8082166001011660ff1990911617905567ffffffffffffffff428116908d1611610f0b57600080fd5b895160ff8c1611610f1b57600080fd5b8994508951604051805910610f2d5750595b90808252806020026020018201604052509350600092505b8951831015610fa35760048a8481518110610f5c57fe5b9060200190602002015181548110610f7057fe5b906000526020600020906004020160010154848481518110610f8e57fe5b60209081029091010152600190920191610f45565b60c0604051908101604052804267ffffffffffffffff1681526020018d67ffffffffffffffff1681526020018c60ff1681526020018b8152602001868152602001858152509150600160038054806001018281611000919061197d565b600092835260209092208591600402018151815467ffffffffffffffff191667ffffffffffffffff919091161781556020820151815467ffffffffffffffff9190911668010000000000000000026fffffffffffffffff0000000000000000199091161781556040820151815460ff919091167001000000000000000000000000000000000270ff00000000000000000000000000000000199091161781556060820151816001019080516110b99291602001906119a9565b506080820151816002019080516110d49291602001906119a9565b5060a0820151816003019080516110ef9291602001906119f4565b5050500390507fab0cb854bf4985f2a74779a5e848b4080deb126d0833eb6aa3239d5e1e663f568c8c60405167ffffffffffffffff909216825260ff1660208201526040908101905180910390a19b9a5050505050505050505050565b60005433600160a060020a0390811691161461116757600080fd5b600160a060020a038116151561117c57600080fd5b6000805473ffffffffffffffffffffffffffffffffffffffff1916600160a060020a0392909216919091179055565b60088054829081106111b957fe5b600091825260209091200154905081565b60006111d4611a31565b6000600160a060020a033316158015906111ed57508315155b15156111f857600080fd5b60a0604051908101604090815267ffffffffffffffff42168252600160a060020a0333166020830152810185905260646060820152600060808201526004805491935060019180830161124b8382611a5f565b600092835260209092208591600402018151815467ffffffffffffffff191667ffffffffffffffff9190911617815560208201518154600160a060020a039190911668010000000000000000027fffffffff0000000000000000000000000000000000000000ffffffffffffffff90911617815560408201516001820155606082015181600201556080820151600391909101805460ff1916911515919091179055500390507f76132e572dfc008b139657cf5c9ddbed5df48e5d9eac3df431a8dc6653d6683f42828660405167ffffffffffffffff909316835260208301919091526040808301919091526060909101905180910390a19392505050565b60008060008060008060048781548110151561136257fe5b6000918252602090912060049091020180546001820154600283015460039093015467ffffffffffffffff83169b68010000000000000000909304600160a060020a03169a5090985091965060ff909116945092505050565b60096020526000908152604090205460ff1681565b600154600160a060020a031681565b60008054819033600160a060020a039081169116148061140d575060015433600160a060020a039081169116145b80611426575060025433600160a060020a039081169116145b151561143157600080fd5b821580159061146057507f6e6f7468696e67000000000000000000000000000000000000000000000000008314155b151561146b57600080fd5b5060009050805b60085481101561152157600880548491908390811061148d57fe5b6000918252602090912001541415611519576008546001925082901115611519576008805460001981019081106114c057fe5b9060005260206000209001546008828154811015156114db57fe5b6000918252602090912001556008805460001981019081106114f957fe5b60009182526020822001556008805490611517906000198301611911565b505b600101611472565b81151561152d57600080fd5b505050565b60005433600160a060020a039081169116148061155d575060015433600160a060020a039081169116145b80611576575060025433600160a060020a039081169116145b151561158157600080fd5b600160a060020a038116151561159657600080fd5b6002805473ffffffffffffffffffffffffffffffffffffffff1916600160a060020a0392909216919091179055565b600254600160a060020a031681565b60008054819081908190819068010000000000000000900467ffffffffffffffff16421061160157600080fd5b611609611859565b6003805491965060001982019550908590811061162257fe5b9060005260206000209060040201925060009150600090505b60028301548110156117755784836002018281548110151561165957fe5b906000526020600020900154141561176d576002830154600192508290111561176d57600283018054600019810190811061169057fe5b90600052602060002090015483600201828154811015156116ad57fe5b60009182526020909120015560028301546003840180549091600019019081106116d357fe5b90600052602060002090015483600301828154811015156116f057fe5b600091825260209091200155600283018054600019810190811061171057fe5b6000918252602082200155600283015460038401805490916000190190811061173557fe5b600091825260208220015560028301805490611755906000198301611911565b506003830180549061176b906000198301611911565b505b60010161163b565b81151561178157600080fd5b5050505050565b60076020526000908152604090205481565b6000805433600160a060020a03908116911614806117c6575060015433600160a060020a039081169116145b806117df575060025433600160a060020a039081169116145b15156117ea57600080fd5b8115156117f657600080fd5b5060005b60085481101561183457600880548391908390811061181557fe5b600091825260209091200154141561182c57600080fd5b6001016117fa565b60088054600181016118468382611911565b5060009182526020909120019190915550565b60008080805b6004548110156118ec5733600160a060020a031660048281548110151561188257fe5b6000918252602090912060049091020154680100000000000000009004600160a060020a03161480156118d7575060048054829081106118be57fe5b600091825260209091206003600490920201015460ff16155b156118e457600192508091505b60010161185f565b8215156118f857600080fd5b5092915050565b60206040519081016040526000815290565b81548183558181151161152d5760008381526020902061152d918101908301611a8b565b60c06040519081016040908152600080835260208301819052908201526060810161195e6118ff565b815260200161196b6118ff565b81526020016119786118ff565b905290565b81548183558181151161152d5760040281600402836000526020600020918201910161152d9190611aa5565b8280548282559060005260206000209081019282156119e4579160200282015b828111156119e45782518255916020019190600101906119c9565b506119f0929150611a8b565b5090565b8280548282559060005260206000209081019282156119e4579160200282015b828111156119e45782518255602090920191600190910190611a14565b60a0604051908101604090815260008083526020830181905290820181905260608201819052608082015290565b81548183558181151161152d5760040281600402836000526020600020918201910161152d9190611aff565b610a1091905b808211156119f05760008155600101611a91565b610a1091905b808211156119f057805470ffffffffffffffffffffffffffffffffff191681556000611ada6001830182611b55565b611ae8600283016000611b55565b611af6600383016000611b55565b50600401611aab565b610a1091905b808211156119f05780547fffffffff00000000000000000000000000000000000000000000000000000000168155600060018201819055600282015560038101805460ff19169055600401611b05565b508054600082559060005260206000209081019061074b9190611a8b5600a165627a7a7230582078a9a036f8fa696338952136a4f51c11ed885c9726dc8d325ef9c293931b39ab0029', 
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
INFO [05-06|12:14:06] Submitted contract creation              fullhash=0x074d10b8fe1f8f3a81465ad82bdb780c2b526f12c4e5c3c3d34c2978e6788726 contract=0x3C1f2863ad136377d21144C5402155546c0251AD
null [object Object]
INFO [05-06|12:14:06] Commit new mining work                   number=22 txs=1 uncles=0 elapsed=698.637µs
INFO [05-06|12:14:06] Successfully sealed new block            number=22 hash=8a7396…4f8c47
undefined
> INFO [05-06|12:14:06] 🔗 block reached canonical chain          number=17 hash=919882…190b30
INFO [05-06|12:14:06] 🔨 mined potential block                  number=22 hash=8a7396…4f8c47
INFO [05-06|12:14:06] Commit new mining work                   number=23 txs=0 uncles=0 elapsed=671.563µs
WARN [05-06|12:14:06] Block sealing failed                     err="waiting for transactions"
null [object Object]
Contract mined! address: 0xe3a6f7faafdfac71532bcfc8e52398a74fe804e4 transactionHash: 0xed6afbb3c9ab4a2c3dac6b02fd2a749d5b8f63ba5851fd4180abd73d40aadb1d
null [object Object]
Contract mined! address: 0x3c1f2863ad136377d21144c5402155546c0251ad transactionHash: 0x074d10b8fe1f8f3a81465ad82bdb780c2b526f12c4e5c3c3d34c2978e6788726
```


Start to interact with the smart contract
```js
//Check roles
> meetupbase.organiserAddress()
"0x1c8be987ba6304e50ed20decf99beaf5ce7aaced"
> eth.accounts[0]
"0x1c8be987ba6304e50ed20decf99beaf5ce7aaced"
> meetupbase.assistantAddress_1()
"0x1c8be987ba6304e50ed20decf99beaf5ce7aaced"
> meetupbase.assistantAddress_2()
"0x1c8be987ba6304e50ed20decf99beaf5ce7aaced"

// Add food option
> meetupbase.addFoodOption("noodle", {from: eth.accounts[0]})
INFO [05-06|12:29:31] Submitted transaction                    fullhash=0xf9adc8e52a25cc9aeb354b9e19137d3b44c050f9ed0a8ea2034a0f1dfb69b009 recipient=0x3C1f2863ad136377d21144C5402155546c0251AD
"0xf9adc8e52a25cc9aeb354b9e19137d3b44c050f9ed0a8ea2034a0f1dfb69b009"
> INFO [05-06|12:29:31] Commit new mining work                   number=24 txs=1 uncles=0 elapsed=694.988µs
INFO [05-06|12:29:31] Successfully sealed new block            number=24 hash=0a576d…eb6c75
INFO [05-06|12:29:31] 🔗 block reached canonical chain          number=19 hash=a34064…22fab7
INFO [05-06|12:29:31] 🔨 mined potential block                  number=24 hash=0a576d…eb6c75
INFO [05-06|12:29:31] Commit new mining work                   number=25 txs=0 uncles=0 elapsed=445.167µs
WARN [05-06|12:29:31] Block sealing failed                     err="waiting for transactions"
> meetupbase.getFoodOptionCount()
7
```