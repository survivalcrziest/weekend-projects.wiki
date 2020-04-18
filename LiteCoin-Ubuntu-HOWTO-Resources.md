2019.12.27

'Twas the night after Christmas. Decided to try my hand out at cryptocurrency mining. Below are the notes from my little tumble down the crypto shaft.

0. Considerations
    * **Which cryptocurrency?** BitCoin was the original, but it has since been copied (technically, forked). I was tempted to try out Ethereum. Eventually I settled on LiteCoin since it seemed the simplest and most straightforward to start out with, even though it's not the most valuable. 
        * Major difference: BitCoin uses SHA-256 algorithm for proof-of-work, whereas LiteCoin uses Scrypt. Why is this significant? See next point. 
    * **Mining Software: CPU, GPU, Custom Hardware or Cloud** I chose CPU since my goal was to understand the tech. If you want to make money, you're reading the wrong guide :)
    * **Solo vs Pool** If you want to get a non-negative RoI, you should join a mining pool. See [Solo Mining](https://github.com/survivalcrziest/weekend-projects/wiki/LiteCoin-Ubuntu-HOWTO-Resources#solo-mining) below
        * You might also want to read up on [Stratum](https://en.bitcoin.it/wiki/Stratum_mining_protocol), an overlay protocol to support pooled mining, as a replacement for the older getwork protocol
    * **Software vs Hardware Wallets** Hardware Wallets like [Ledger](https://www.ledger.com/) are cool but not essential for beginners

1. Update Ubuntu
   * GRUB fix: https://askubuntu.com/questions/452631/ubuntu-14-04-doesn-t-boot-after-upgrade-from-12-04-installed-inside-windows-8-1

2. Update nVidia Drivers. Also need to switch display managers, because why should life be easy:
    * https://askubuntu.com/questions/1107132/cant-boot-after-upgrading-from-16-04-to-18-04
    * https://stackoverflow.com/questions/24390076/gdm-display-manager-fails-to-display-login
    * https://www.mvps.net/docs/install-nvidia-drivers-ubuntu-18-04-lts-bionic-beaver-linux/
    * https://linoxide.com/linux-how-to/install-nvidia-drivers-ubuntu/

3. Install and setup a **Crypto Wallet**. Instructions for **LiteCoin Core** client:
    * "Getting Started": https://litecoin.info/index.php/Main_Page
    * It's helpful to start with the GUI (`litecoin-qt`) to figure things out and later switch to the CLI version (`litecoind`) for better performance: https://litecoin.info/index.php/Litecoin.conf
    * Get bootstrap.dat to speed up the initial time taken by the LiteCoin Core to sync with the current blockchain: https://litecoin.info/index.php/Bootstrap.dat

4. Install and setup a **Mining Software**. Instructions for **CPU Miner**:
    * A fairly comprehensive guide is here: https://ubuntuhak.blogspot.com/2013/04/litecoin-basics-and-ubuntu.html
        * I chose [CPU Miner](https://github.com/pooler/cpuminer) (`minerd`) as the back end to do the actual mining. Integrating it with LiteCoin involves essentially placing it in the same folder as the LiteCoin Core client
    * More details on CPU Miner: https://bitcointalk.org/index.php?topic=55038.0

5. [Solo Mining](#solo-mining)
    * In the initial days of cryptocurrency mining, it was possible to mine "solo" - using your own CPU/GPU. Later on joining "mining pools" became more effective, because the cost of owning and operating [custom mining hardware](https://coincentral.com/best-litecoin-mining-hardware/) as an individual miner began to outweigh potential rewards. More info: https://www.investopedia.com/terms/m/mining-pool.asp
    * Solo mining is now largely considered a waste of time, but makes for a decent exploratory project
    * Here's a guide: https://forums.evga.com/Guide-How-To-Solo-Mine-m2091247.aspx
    * And some troubleshooting tips:
        * https://litecointalk.io/t/litecoin-qt-server-configuration/13303
        * https://github.com/litecoin-project/litecoin/issues/368
