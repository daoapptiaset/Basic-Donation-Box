# Basic-Donation-Box
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract DonationBox {
    address payable public beneficiary;
    uint256 public totalDonated;

    constructor(address payable _beneficiary) {
        beneficiary = _beneficiary;
    }

    receive() external payable {
        totalDonated += msg.value;
    }

    function withdraw() external {
        require(msg.sender == beneficiary, "Only beneficiary");
        uint256 balance = address(this).balance;
        beneficiary.transfer(balance);
        totalDonated = 0; // reset cho gọn
    }
}
