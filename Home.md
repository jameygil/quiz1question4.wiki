var i = function isPrime(n) {
    if (n % 1 === 0 && n % n === 0) {
        return true; 
    } else {
        return false;
    }
};