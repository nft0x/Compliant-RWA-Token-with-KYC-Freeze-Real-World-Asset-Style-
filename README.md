# Compliant-RWA-Token-with-KYC-Freeze-Real-World-Asset-Style-
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/AccessControl.sol";

contract RWAToken is ERC20, AccessControl {
    bytes32 public constant COMPLIANCE_ROLE = keccak256("COMPLIANCE_ROLE");
    mapping(address => bool) public isCompliant;
    mapping(address => bool) public isFrozen;

    constructor(string memory name, string memory symbol, address complianceAdmin)
        ERC20(name, symbol)
    {
        _grantRole(DEFAULT_ADMIN_ROLE, complianceAdmin);
        _grantRole(COMPLIANCE_ROLE, complianceAdmin);
    }

    function approveUser(address user) external onlyRole(COMPLIANCE_ROLE) {
        isCompliant[user] = true;
    }

    function freeze(address user) external onlyRole(COMPLIANCE_ROLE) {
        isFrozen[user] = true;
    }

    function _update(address from, address to, uint256 value) internal override {
        if (from != address(0)) require(isCompliant[from] && !isFrozen[from], "Not compliant");
        if (to != address(0)) require(isCompliant[to] && !isFrozen[to], "Not compliant");
        super._update(from, to, value);
    }

    function mint(address to, uint256 amount) external onlyRole(COMPLIANCE_ROLE) {
        require(isCompliant[to], "Not compliant");
        _mint(to, amount);
    }
}
