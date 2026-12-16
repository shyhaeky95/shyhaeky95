# On-chain forensics

I re-measure the crypto numbers everyone else copies, and report the gap upstream where it can be fixed.

**Method:** each finding states its source and how it was measured, pins on-chain reads to a block where that is possible, marks figures that could only be recorded, and names what would prove it wrong.

I choose what to measure, decide what is published, and answer for the conclusions. I use AI agents to draft text and code and to run the checks.

I publish on-chain research through BlockPinned — [blockpinned.com](https://blockpinned.com) · [@blockpinned](https://x.com/blockpinned).

## Public findings

Some of these have reproductions, with the data and checks you can run yourself, in [onchain-findings](https://github.com/shyhaeky95/onchain-findings).

| Where | What was wrong | Outcome |
|---|---|---|
| [DefiLlama · Pendle fees, my PR #11879](https://github.com/DefiLlama/dimension-adapters/pull/11879) | Every listed token reaching Pendle's treasury is booked as fees, whoever sends it. That included reward funding on Berachain (308,862.88 WBERA, 2025-05-09), an Aave flash loan routed through an expired YT on Arbitrum (2025-04-26) and GHO rewards forwarded on Ethereum (2025-07-23): 7 transfers, $1,436,445 of daily revenue in a local replay. 7 of the adapter's 13 chains scanned in full | Merged on 2026-12-12; refill pending |
| [DefiLlama · Pendle fees, my PR #11788](https://github.com/DefiLlama/dimension-adapters/pull/11788) | Reward tokens were booked once when they reached Pendle's treasury and again when the treasury forwarded them to its airdrop distributor: $312,997 of SPK on Ethereum (2025-08-22) and $79,519 of WBERA on Berachain (2025-05-27). All 13 chains in the adapter checked · [reproduction](https://github.com/shyhaeky95/onchain-findings/tree/main/findings/pendle-reward-token-airdrop-overlap) | Merged on 2026-12-10; refill of the two days pending |
| [DefiLlama · Uniswap v4 fees, Robinhood Chain](https://github.com/DefiLlama/dimension-adapters/issues/8242) | Daily fees for 2026-07-16 overstated ~3.9×: every swap was priced in currency0, including thin meme pairs | Fixed in [#8376](https://github.com/DefiLlama/dimension-adapters/pull/8376). The fix author's re-run of that day: $1.313M vs my $1.286M (about 2% apart) |
| [DefiLlama · Uniswap v4 TVL, BSC](https://github.com/DefiLlama/DefiLlama-Adapters/issues/20659) | ~$5.6B of reported TVL came from one token whose two price sources differed by ~2.5×10⁸ · [reproduction](https://github.com/shyhaeky95/onchain-findings/tree/main/findings/20659-defillama-uniswap-v4-bsc) | Fixed in [#20690](https://github.com/DefiLlama/DefiLlama-Adapters/pull/20690) |
| [DefiLlama · NEAR revenue](https://github.com/DefiLlama/dimension-adapters/issues/9676) | Revenue before 2026-06-19 still counted 100% of gas fees, overstating it by $5.37M | History refilled |
| [DefiLlama · Rocket Pool fees](https://github.com/DefiLlama/dimension-adapters/issues/8812) | Saturn 1 megapool reward deposits were skipped: 78.23 ETH of rETH rewards missing · [reproduction](https://github.com/shyhaeky95/onchain-findings/tree/main/findings/8812-defillama-rocketpool-megapools) | Fixed in [#8833](https://github.com/DefiLlama/dimension-adapters/pull/8833) |
| [DefiLlama · Uniswap v3, Robinhood Chain](https://github.com/DefiLlama/dimension-adapters/issues/8480) | Chain missing from the fee-switch config, so holders revenue was empty | Fixed in [#8484](https://github.com/DefiLlama/dimension-adapters/pull/8484) |
| [DefiLlama · Uniswap v3, Unichain](https://github.com/DefiLlama/dimension-adapters/issues/8849) | Missing fee-switch date, so holders revenue was reported as 0 | Fixed in [#9069](https://github.com/DefiLlama/dimension-adapters/pull/9069) |
| [DefiLlama · SSV operator fees](https://github.com/DefiLlama/dimension-adapters/issues/10312) | ETH operator fees are weighted by validator count instead of effective balance: ~28–34% low per day (18–20 Oct 2026) | Fixed in [#10427](https://github.com/DefiLlama/dimension-adapters/pull/10427) |
| [DefiLlama · pump.fun platform fee, review on #10281](https://github.com/DefiLlama/dimension-adapters/pull/10281#issuecomment-6308624282) | The fee filter covered only the original wallet; platform fees moved to a second wallet on 2026-10-19, so the refill from 2026-10-16 would miss them | Fixed in [#10281](https://github.com/DefiLlama/dimension-adapters/pull/10281): second fee wallet included |
| [DefiLlama · pump.fun Mayhem fees, review on #11611](https://github.com/DefiLlama/dimension-adapters/pull/11611#issuecomment-7686582610) | *Estimate, not yet confirmed upstream:* Mayhem coins pay their fee to eight reserved recipients, but the adapter tracks one. Fees paid to the other seven, and Mayhem fees swept from the curve, still get the 0.5 protocol split. On-chain estimate for 2026-12-13: protocol revenue about 3.4% low ($13.2k) even with the single-wallet fix discussed in the PR | Open |
| [DefiLlama · Aave holders revenue](https://github.com/DefiLlama/dimension-adapters/issues/10535) | Three June 2026 transfers from two EOAs are still counted as buybacks, so 2026-06-24 shows as the last buyback; the DAO's last buy settled on 2026-04-19 | Fixed in [#10574](https://github.com/DefiLlama/dimension-adapters/pull/10574) |
| [DefiLlama · Pump parent totals](https://github.com/DefiLlama/dimension-adapters/issues/10311) | Parent totals include the doublecounted Mobile App listing: 7.03% of reported September revenue | Fixed in [#10450](https://github.com/DefiLlama/dimension-adapters/pull/10450) |
| [DefiLlama · NEAR fees after v87](https://github.com/DefiLlama/dimension-adapters/issues/10919) | Protocol v87 (2026-11-04) removed developer gas rewards, but 30% of NEAR gas fees is still booked as developer rewards: $6,729 over 5–11 Nov 2026 | Fixed in [#10943](https://github.com/DefiLlama/dimension-adapters/pull/10943) |
| [DefiLlama · Solana base fee](https://github.com/DefiLlama/dimension-adapters/issues/10930) | Base fee is counted per transaction, not per fee-bearing signature: on sampled blocks the burn is 7.0–9.8% above `tx_count × 2,500` | Fixed in [#10944](https://github.com/DefiLlama/dimension-adapters/pull/10944) |
| [DefiLlama · Solana burn after Alpenglow](https://github.com/DefiLlama/dimension-adapters/issues/11172) | *Scope question, not a bug report:* since Alpenglow (2026-10-21) the validator admission ticket (VAT) burn sits outside the chain fee series; 13,875.2 SOL was burned 2026-10-22 → 2026-11-18, about 1.26× the series converted to SOL | Open |
| [Sky · Atlas A.2.3.1.2.4](https://github.com/sky-ecosystem/next-gen-atlas/issues/306) | 976,150.62 SKY bought back by the Smart Burn Engine, with no reduction in `totalSupply` · [reproduction](https://github.com/shyhaeky95/onchain-findings/tree/main/findings/306-sky-atlas-burn) | Answered: to be burned in a future executive vote. Up to 2026-10-22, two burns sent from `MCD_PAUSE_PROXY` (2026-09-13, 2026-10-12) each equal, within 1 SKY, 10/55 of the SKY bought back in the period before (Aug 17–31; September) |
| [Hyperliquid · public EVM RPC](https://github.com/hyperliquid-dex/node/issues/158) | `eth_call` and `eth_getCode` return latest state when asked for a block the endpoint does not support | Open |
| [Stellar · dashboard](https://github.com/stellar/dashboard/issues/363) | `sdfMandate` sums 15 accounts; the Lumens docs and Mandate page list 13 | Open |
| [Stellar · dashboard, circulating supply](https://github.com/stellar/dashboard/issues/372) | *Question, not a bug report:* one account holds 3.35B XLM, 9.41% of reported circulating supply on 2026-12-08. Mandate signing keys alone meet its payment threshold, but `common/lumens.js` counts it as circulating | Open |
| [DefiLlama · pump.fun volume history](https://github.com/DefiLlama/dimension-adapters/issues/10310) | *Estimate, not yet confirmed upstream:* stored daily volume ran at a median 0.72 of the fee-implied level from 2025-06-11 to 2026-10-08, about $12.8B below it in total; refill requested | Open |
| [USD.AI · governance parameters doc](https://github.com/usdai-foundation/usdai-governance-contracts/issues/7) | `docs/PARAMETERS.md` lists quorum 5%, proposal threshold 10 million and a 1-week vote; the Governor on Arbitrum is at 7%, 125M CHIP and 10 days, and its threshold was 100M from deployment | Open |
| [Livepeer · docs, treasury reward cut](https://github.com/livepeer/docs/issues/1025) | Three docs pages still show the treasury reward cut as 0% (paused); on-chain it has been 10% since LIP-123 took effect in round 4377 (2026-10-20) | Open |
| [DefiLlama · Kaito Launchpad fees](https://github.com/DefiLlama/dimension-adapters/issues/11650) | The series had no entry for 2025-07-25, the adapter's start date; the two projects that started that day (6,992,393 USD raised) were missing, about $349,620 in fees under the adapter's 5% | History refilled |
| [Lido · withdrawal time estimate](https://github.com/lidofinance/withdrawals-api/issues/374) | *Question, not a bug report:* the estimator counts every Lido validator with a withdrawable epoch, including 11,119 validators being consolidated (355,881 ETH) whose balance stays staked; leaving that balance out moves the estimate for two queued requests from 2026-12-20 and 2026-12-25 to 2027-01-01 and 2027-01-08 | Open |

## Public statements checked

Statements by crypto projects set next to on-chain data or the project's own API, with a reproduction for each.

| Statement | What the data shows | |
|---|---|---|
| Hyper Foundation and Hyperliquid docs: Assistance Fund HYPE is burned, "removing the tokens permanently from the circulating and total supply" | On 2026-11-26, Hyperliquid's Info API excluded the fund from `circulatingSupply`; under the supply-accounting model stated in the case (genesis supply minus deductions, with no subsequent additions), its `totalSupply` still counted at least 48.02M of the fund's 49.35M HYPE | [reproduction](https://github.com/shyhaeky95/onchain-findings/tree/main/findings/hyperliquid-assistance-fund-supply) |
| Pendle's Notion page for data platforms (marked Archived): reward tokens and the tokens distributed through the Airdrop Distribution contract "don't overlap", so the double count "hasn't happened" | On 2025-08-22 the treasury sent 4,097,523 SPK, the only reward token of SY-staking-USDS at that block, to that contract; at least 34,343.91 of it had come from that SY's YT | [reproduction](https://github.com/shyhaeky95/onchain-findings/tree/main/findings/pendle-reward-token-airdrop-overlap) |

---

*Private activity on this profile is a daily measurement desk. Public findings land upstream first.*
