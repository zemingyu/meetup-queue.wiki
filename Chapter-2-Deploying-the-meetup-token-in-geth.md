Solidity code
```js
// const Web3 = require('web3');
// const web3 = new Web3(ganache.provider());
const moment = require('moment');

var MeetupBase = artifacts.require("./MeetupBase.sol");
var meetupBaseInstance;


const timeTravel = function (time) {
  return new Promise((resolve, reject) => {
    web3.currentProvider.sendAsync({
      jsonrpc: "2.0",
      method: "evm_increaseTime",
      params: [time], // 86400 is num seconds in day
      id: new Date().getTime()
    }, (err, result) => {
      if(err){ return reject(err) }
      return resolve(result)
    });
  })
}
//To add some time, just use this:
// await timeTravel(86400 * 3) //3 days later


// Convert string to datetime
// datetimeStr must be in this format: '17-09-2013 10:08'
const parseDateTime = function (dateTimeStr) {
  var dateTimeParts = dateTimeStr.split(' '),
      timeParts = dateTimeParts[1].split(':'),
      dateParts = dateTimeParts[0].split('-'),
      dateTime;
  dateTime = new Date(dateParts[2], parseInt(dateParts[1], 10) - 1, dateParts[0], timeParts[0], timeParts[1]);
  return dateTime.getTime()/1000; // convert to seconds
}


const getMeetupRegisterdUsers = async () => {

  // console.log("Registered User Addresses: ")
  // console.log(_registrationList);
  console.log("Registered Users Names: ")            
  console.log(_registeredUserNames.map(
    (x) => {return web3.toAscii(x).replace(/\u0000/g, '')}));      
  // console.log(_registeredUserNames.map(
  //   (x) => {return web3.toUtf8(x)}));      

}

const getUserHelper = async (id) => {
  let attrs = await meetupBaseInstance.getUser(id);
  return {
    userCreateTime: moment.unix(attrs[0].toNumber()).format('dddd, MMMM Do, YYYY h:mm:ss A'),
    userAddress: attrs[1],
    userName: web3.toAscii(attrs[2]).replace(/\u0000/g, ''),
    userPoints: attrs[3].toNumber(),
    hasDeregistered: attrs[4]
  };    
}

contract('MeetupBase', function([admin, organiser, assistant1, assistant2, 
                                 presenter1, attendee1, anyone]) {
  
  beforeEach('setup contract for each test', async function () {
    // transfer roles
    meetupBaseInstance = await MeetupBase.new();    
    await meetupBaseInstance.setOrganiser(organiser, {from: admin});    
    await meetupBaseInstance.setAssistant_1(assistant1, {from: admin});    
    await meetupBaseInstance.setAssistant_2(assistant2, {from: admin});    

    // create users
    await meetupBaseInstance.createUser("Zeming Yu", {from: admin});
    await meetupBaseInstance.createUser("BokkyPooBah", {from: organiser});      
    await meetupBaseInstance.createUser("David Lim", {from: assistant1});      
    await meetupBaseInstance.createUser("James Zaki", {from: assistant2});      
    await meetupBaseInstance.createUser("Sanjev Sunder", {from: presenter1});      
    await meetupBaseInstance.createUser("Andrew", {from: attendee1});         

    // setup an event for testing
    dateTimeStr = '22-06-2019 14:16';

    beforeCount = await meetupBaseInstance.getMeetupCount();
    await meetupBaseInstance.createMeetup(parseDateTime(dateTimeStr), 10, [1, 4], "pizza", {from: organiser});
    afterCount = await meetupBaseInstance.getMeetupCount();
    assert.equal(beforeCount.toNumber(), afterCount.toNumber()-1);

  });

  describe('Initial meetup setup', async () => {
    it('has initial organiser and assistants', async () => {
      assert.equal(await meetupBaseInstance.organiserAddress(), organiser);
      assert.equal(await meetupBaseInstance.assistantAddress_1(), assistant1);
      assert.equal(await meetupBaseInstance.assistantAddress_2(), assistant2);
    });

    it('can deregister a user', async () => {
      userAttr = await getUserHelper(5);      
      assert.equal(userAttr.userName, "Andrew");
      assert.equal(userAttr.hasDeregistered, false);
      await meetupBaseInstance.deregisterUser(5, {from: attendee1});      
      userAttr = await getUserHelper(5);      
      assert.equal(userAttr.hasDeregistered, true);            
    })

  });


  describe('Food option admin', async () => {
    it('can display food options', async () => {
      foodOptionCount = await meetupBaseInstance.getFoodOptionCount.call();      

      var expectedFoodOptions = ['nothing', 'pizza', 'sushi', 'salad', 'burito', 'subway'];
      for (i = 0; i < foodOptionCount; i++) { 
        // console.log(await meetupBaseInstance.foodOptions(i));        
        // console.log(web3.toAscii(await meetupBaseInstance.foodOptions(i)));
        assert.equal(web3.toAscii(await meetupBaseInstance.foodOptions(i)).replace(/\u0000/g, ''), 
          expectedFoodOptions[i]);
      }      
    });

    it('can add food options', async () => {     
      await meetupBaseInstance.addFoodOption("noodle", {from: organiser});    

      foodOptionCount = await meetupBaseInstance.getFoodOptionCount.call();      
      var expectedFoodOptions = ['nothing', 'pizza', 'sushi', 'salad', 'burito', 'subway', 'noodle'];
      for (i = 0; i < foodOptionCount; i++) { 
        assert.equal(web3.toAscii(await meetupBaseInstance.foodOptions(i)).replace(/\u0000/g, ''), 
          expectedFoodOptions[i]);
      }      
    });

    it('can remove food options', async () => {     
      await meetupBaseInstance.removeFoodOption("pizza", {from: organiser});    

      foodOptionCount = await meetupBaseInstance.getFoodOptionCount.call();      
      var expectedFoodOptions = ['nothing', 'subway', 'sushi', 'salad', 'burito'];
      for (i = 0; i < foodOptionCount; i++) { 
        assert.equal(web3.toAscii(await meetupBaseInstance.foodOptions(i)).replace(/\u0000/g, ''), 
          expectedFoodOptions[i]);
      }      
    });
  });


  describe('Meetup events', async () => {

    it('can create 1 meetup event', async () => {
      dateTimeStr = '22-06-2019 14:16';
      dateTimeStr2 = moment.unix(parseDateTime(dateTimeStr)).format('dddd, MMMM Do, YYYY h:mm:ss A');

      // console.log(parseDateTime(dateTimeStr));
      // console.log(dateTimeStr2);
      // console.log(parseDateTime('22-03-2018 10:15').toString());// This only works in a webpage

      beforeCount = await meetupBaseInstance.getMeetupCount();
      // await timeTravel(86400 * 1); //9 days later
      // await web3.currentProvider.send({jsonrpc: "2.0", method: "evm_mine", params: [], id: 0});
      await meetupBaseInstance.createMeetup(parseDateTime(dateTimeStr), 3, [0, 1], "pizza", {from: organiser});
      afterCount = await meetupBaseInstance.getMeetupCount();
      assert.equal(beforeCount.toNumber(), afterCount.toNumber()-1);

      // console.log(await meetupBaseInstance.meetups.call(0))
    });

    it('forbids setting up a meetup event in the past', async () => {
      dateTimeStr = '22-03-2018 14:16';
      dateTimeStr2 = moment.unix(parseDateTime(dateTimeStr)).format('dddd, MMMM Do, YYYY h:mm:ss A');

      try {
        await meetupBaseInstance.createMeetup(parseDateTime(dateTimeStr), 3, [0, 1], "pizza", {from: organiser});
        assert(false);
      } catch (err) {
        assert(err);
      }      
    });

    it('allows people to join the meetup event', async () => {
      // mt = (await meetupBaseInstance.meetups.call(0));
      // console.log(mt);

      // _presenters = (await meetupBaseInstance.getPresenters.call(0));
      // console.log("List of presenters: " + _presenters);

      // Before registering users
      console.log("BEFORE...")
      _registrationList = (await meetupBaseInstance.getRegistrationList.call(0));
      _registeredUserNames = (await meetupBaseInstance.getRegisteredUserNames.call(0));
      getMeetupRegisterdUsers(0);

      // Register users
      await meetupBaseInstance.joinNextMeetup("pizza", {from: admin});
      // await meetupBaseInstance.joinNextMeetup({from: anyone}); //Fails as anyone is not registered

      // After registering users
      console.log("AFTER...")
      _registrationList = (await meetupBaseInstance.getRegistrationList.call(0));
      _registeredUserNames = (await meetupBaseInstance.getRegisteredUserNames.call(0));
      getMeetupRegisterdUsers(0);
      
    });

    it('allows people to join and leave the meetup event', async () => {
      // Before registering users
      console.log("BEFORE...")
      _registrationList = (await meetupBaseInstance.getRegistrationList.call(0));
      _registeredUserNames = (await meetupBaseInstance.getRegisteredUserNames.call(0));
      getMeetupRegisterdUsers(0);

      // Register users
      await meetupBaseInstance.joinNextMeetup("pizza", {from: admin});
      // await meetupBaseInstance.joinNextMeetup({from: anyone}); //Fails as anyone is not registered

      // After registering users
      console.log("AFTER Joining...")
      _registrationList = (await meetupBaseInstance.getRegistrationList.call(0));
      _registeredUserNames = (await meetupBaseInstance.getRegisteredUserNames.call(0));
      getMeetupRegisterdUsers(0);

      // Leave
      await meetupBaseInstance.leaveNextMeetup({from: admin});
      await meetupBaseInstance.leaveNextMeetup({from: organiser});
      // await meetupBaseInstance.leaveNextMeetup({from: presenter1}); //last person is not allowed to leave
      
      
      // After leaving
      console.log("AFTER Leaving...")
      _registrationList = (await meetupBaseInstance.getRegistrationList.call(0));
      _registeredUserNames = (await meetupBaseInstance.getRegisteredUserNames.call(0));
      getMeetupRegisterdUsers(0);

      
    });

    it('can find the winning food option', async () => {
      await meetupBaseInstance.joinNextMeetup("nothing", {from: admin});
      // await meetupBaseInstance.joinNextMeetup("pizza", {from: organiser}); //Can't join twice
      await meetupBaseInstance.joinNextMeetup("sushi", {from: assistant1});
      await meetupBaseInstance.joinNextMeetup("sushi", {from: assistant2});
      await meetupBaseInstance.joinNextMeetup("nothing", {from: attendee1});

      winningFood = web3.toAscii(await meetupBaseInstance.getWinningFood({from: admin})).replace(/\u0000/g, '');
      console.log(winningFood);

    });

    it('can clear food option votes to prepare for the next round of voting', async () => {
      await meetupBaseInstance.joinNextMeetup("pizza", {from: admin});
      winningFood = web3.toAscii(await meetupBaseInstance.getWinningFood({from: admin})).replace(/\u0000/g, '');
      console.log("1st round winner: " + winningFood);

      await meetupBaseInstance.clearFoodVotes({from: organiser});

      await meetupBaseInstance.joinNextMeetup("sushi", {from: assistant1});
      await meetupBaseInstance.joinNextMeetup("sushi", {from: assistant2});
      await meetupBaseInstance.joinNextMeetup("nothing", {from: attendee1});

      winningFood = web3.toAscii(await meetupBaseInstance.getWinningFood({from: admin})).replace(/\u0000/g, '');
      console.log("2nd round winner: " + winningFood);
    });

  });
});




  // describe('Initial meetup setup', () => {
  //   it('can register Zeming Yu', async () => {
  //     await meetupBaseInstance.registerUser("Zeming Yu", {from: admin});      
  //     assert.equal(await meetupBaseInstance.userToAddress.call("Zeming Yu"), admin);
  //   });

  //   it('can register BokkyPooBah', async () => {
  //     await meetupBaseInstance.registerUser("BokkyPooBah", {from: organiser});      
  //     assert.equal(await meetupBaseInstance.userToAddress.call("BokkyPooBah"), organiser);
  //   });

  //   it('can register David Lim', async () => {
  //     await meetupBaseInstance.registerUser("David Lim", {from: assistant1});      
  //     assert.equal(await meetupBaseInstance.userToAddress.call("David Lim"), assistant1);
  //   });

  //   it('can register James Zaki', async () => {
  //     await meetupBaseInstance.registerUser("James Zaki", {from: assistant2});      
  //     assert.equal(await meetupBaseInstance.userToAddress.call("James Zaki"), assistant2);
  //   });

  //   it('can register Sanjev Sunder', async () => {
  //     await meetupBaseInstance.registerUser("Sanjev Sunder", {from: presenter1});      
  //     assert.equal(await meetupBaseInstance.userToAddress.call("Sanjev Sunder"), presenter1);
  //   });

  //   it('can register Andrew', async () => {      
  //     await meetupBaseInstance.registerUser("Andrew", {from: attendee1});      
  //     assert.equal(await meetupBaseInstance.userToAddress.call("Andrew"), attendee1);
  //   });

  //   it('allows assistants to deregister Zeming Yu', async () => {
  //     await meetupBaseInstance.deregisterUser("Zeming Yu", {from: organiser});      
  //     assert.equal(await meetupBaseInstance.userToAddress.call("Zeming Yu"), 0x0);
  //   });
  // });


// var MeetupBase = artifacts.require("./MeetupBase.sol");
// contract('MeetupBase', function(accounts) {

//   it("...can register user.", function() {
//     return MeetupBase.deployed().then(function(instance) {
//       meetupBaseInstance = instance;

//       return meetupBaseInstance.registerUser("Alice", {from: accounts[0]});
//     }).then(function() {
//       return meetupBaseInstance.userToAddress.call("Alice")
//     }).then(function(reg_addr) {
//       assert.equal(reg_addr, accounts[0], "The user 'Alice' was not registered.");
//     });
//   });

// });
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