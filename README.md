# Condition.sol
Condition.sol
pragma solidity ^0.8.20;
contract Condition {
    function check(uint x) public pure returns(string memory) {
        if(x > 10) return "Big";
        else return "Small";
    }
}
