# NFT-lootbox-random-ish-reward-from-pool-
NFT lootbox (random-ish reward from pool)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/IERC721.sol";

contract Lootbox {
    IERC721 public nft;
    uint256[] public pool;

    constructor(address _nft, uint256[] memory ids) {
        nft = IERC721(_nft);
        pool = ids;
    }

    function open() public payable {
        require(msg.value == 0.01 ether, "Fee");
        require(pool.length > 0, "Empty");

        uint256 idx = uint256(keccak256(abi.encodePacked(block.timestamp, msg.sender))) % pool.length;
        uint256 tokenId = pool[idx];

        pool[idx] = pool[pool.length - 1];
        pool.pop();

        nft.transferFrom(msg.sender, msg.sender, tokenId); // giả định contract đã sở hữu trước
    }
}
