# EtherVault.sol
Contract deployed via Web3 EtherVault.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract EtherVault {
    address public owner;

    constructor() {
        owner = msg.sender;
    }

    function deposit() public payable {}

    function withdrawAll() public {
        require(msg.sender == owner, "Not owner");
        payable(owner).transfer(address(this).balance);
    }
}
