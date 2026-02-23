# generateWallet.js
// First, make sure you have ethers installed: npm install ethers
const { ethers } = require("ethers");

// Generate a new random wallet
const oracleWallet = ethers.Wallet.createRandom();

console.log("=========================================");
console.log("PUBLIC ADDRESS (_backendOracle):");
console.log(oracleWallet.address);
console.log("=========================================");
console.log("PRIVATE KEY (KEEP THIS SECRET):");
console.log(oracleWallet.privateKey);
console.log("=========================================");
