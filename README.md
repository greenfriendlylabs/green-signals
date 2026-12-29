![GreenSignals: trade what happens next](images/banner.png)

# GreenSignals

Yes/No prediction markets on Terra Classic (LUNC).
**The price is the crowd's odds. A winning share pays 1 LUNC.**

**Open:** https://signals.greenfriendlylabs.com/

> **21+ only. You can lose everything you stake.** GreenSignals is not available to residents of the United
> States, the United Kingdom, Germany, France, Australia, Singapore or any other place where it is restricted.

This repository holds information about GreenSignals. The source code is not published.
The screenshots show example markets.

![The home page with the top market](images/home.png)

## Getting started

1. **Look around.** Browsing is free and needs no wallet.
2. **Install [Keplr](https://www.keplr.app/)** and have some LUNC in your wallet.
3. Click **Connect Keplr**. Terra Classic is added to Keplr for you.
4. To buy or to create a market, get the **30 day pass** and accept the terms.
5. Pick **Yes** or **No**, type an amount, check payout and fees, and sign.

## Trading

![A market with the trade panel](images/market.png)

- A price of 34¢ means the market sees about a 34 % chance.
- An automated market maker (LMSR) always quotes a price, so you do not wait for another trader.
- You can sell at any time before trading closes.
- Before you sign you see what you would receive, the fees, the chain tax and your slippage limit.

## Your own market

![The create page](images/create.png)

Write a question, say exactly what counts, add the source that will settle it and choose when trading
closes. You deposit the liquidity (from about 693 LUNC). That is the most you can lose; what is not needed
to pay winners comes back after the result. You earn your creator fee, up to 2 %, on every trade.

## Ideas

![Headlines to start from](images/ideas.png)

The Ideas page lists recent headlines by category. One click takes headline and link into the create form.
You write the question and the rules.

## How results are decided

![A market waiting for its result](images/result.png)

1. After trading closes, a result is **proposed** with a bond. The creator goes first for 24 hours, then anyone can.
2. For **24 hours** anyone can **dispute** it with an equal bond.
3. Without a dispute the result becomes final.
4. A disputed market is **decided by the administrator** within 7 days. The losing side loses its bond.
5. If no decision or no proposal comes in time, the market is **voided** and stakes are refunded.

The bond is 1,000 LUNC, or 10 % of the market's pool if that is more.

## Costs

| Item | Amount |
|---|---|
| 30 day pass | 1,000 LUNC, needed to buy and to create markets. Not refunded |
| Trade fee | 1 % protocol fee plus the creator's fee of 0 to 2 % |
| Claim fee | 0.25 % of winnings |
| Chain burn tax | About 1.5 % of every payout from the contract |
| Network fee | For every transaction you sign |

Selling, claiming, proposing and disputing need no pass.

A referral link gives its owner 20 % of the protocol fee of the trades made through it.

## Know the risks

- **You can lose 100 % of what you stake.** There is no insurer and no guarantee fund.
- **Software bugs** can cause permanent loss. Transactions cannot be reversed.
- **The administrator** decides disputed results, can pause new markets and buying, can void open markets
  and can replace the contract code. A replacement could move any money held by the contract.
- **A wrong proposal that nobody disputes becomes final.** Check the markets you hold.
- **Information is not equal.** Someone may know the outcome before trading closes.

## Contract (columbus-5)

`terra176ykqvsuccaqsn8l3mqjnq6x7zkkrqrqxcxzz78drm58jmfe6yqq2ptu77`

**The earlier version of GreenSignals is superseded. Do not send money to any other address.** Open claims
from it are under **v1 claims** at the bottom of the website.

## Something is broken

[Open an issue](https://github.com/greenfriendlylabs/green-signals/issues) and say what you did and what
happened. **Never post your recovery phrase or private key, and give it to nobody who asks for it.**

## Links

- [Website](https://www.greenfriendlylabs.com/)
- [Twitter](https://twitter.com/GreenFrndLabs)
