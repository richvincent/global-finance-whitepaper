# CHAPTER SEVEN

**Stablecoins: Synthetic Dollar Hegemony and Algorithmic Stability**

*"Stablecoins are the killer app of cryptocurrency. They combine the benefits of blockchain—instant settlement, global accessibility, censorship resistance—with the stability of fiat currency."* — Jeremy Allaire, Circle CEO

## 7.1 The Volatility Problem and the Demand for Stability

Bitcoin's price volatility—appreciating 20,000% from 2011 to 2021 but suffering drawdowns exceeding 80% multiple times—makes it unsuitable as a medium of exchange or unit of account. Merchants cannot price goods in a currency that might decline 30% in a week. Lenders cannot denominate loans in an asset that might double before repayment, making the debt ruinous for borrowers.

This volatility stems from Bitcoin's fixed supply meeting variable demand. As economist Milton Friedman observed, price stability requires elastic supply responding to demand fluctuations. Central banks achieve this by expanding money supply when demand increases and contracting when it falls. Bitcoin's algorithmic supply schedule—capped at 21 million coins regardless of demand—guarantees price volatility.

The result is a paradox: blockchain infrastructure offers superior settlement—faster, cheaper, more accessible than traditional banking—but native cryptocurrencies are too volatile for most financial applications. DeFi protocols need stable units for lending, collateral, and liquidity provision. Users need stable assets for savings and payments.

Stablecoins resolve this paradox by pegging digital tokens to fiat currencies—typically the U.S. dollar—combining blockchain infrastructure with price stability. As of 2024, stablecoin market capitalization exceeds $150 billion, with daily transaction volumes often surpassing $50 billion—demonstrating massive demand for blockchain-native stable value.

Former Federal Reserve Governor Randal Quarles observed: "Stablecoins are attempting to replicate what banks do—create monetary instruments redeemable at par—but on blockchain rails. This is innovation with profound implications for monetary transmission and financial stability."

## 7.2 Fiat-Collateralized Stablecoins: Synthetic Eurodollars

The simplest stablecoin model mirrors traditional currency boards: for each token issued, the issuer holds equivalent reserves in fiat currency or highly liquid assets. Tether (USDT) and USD Coin (USDC) are the dominant examples, collectively exceeding $130 billion in circulation.

### The Mechanics of USDC

Circle, issuing USDC in partnership with Coinbase, maintains this model transparently:

1. **Issuance**: A user deposits $1 million to Circle's bank account; Circle mints and transfers 1 million USDC to the user's wallet
2. **Circulation**: USDC trades freely on blockchain networks; Circle maintains no control over secondary transfers
3. **Redemption**: A user sends 1 million USDC to Circle; Circle burns the tokens and wires $1 million to the user's bank account

The peg is maintained through arbitrage. If USDC trades at $1.01, arbitrageurs buy dollars, mint USDC at $1, sell at $1.01, and profit $0.01 per token—increasing supply until price returns to $1. If USDC trades at $0.99, arbitrageurs buy USDC, redeem for $1, and profit $0.01—decreasing supply until price recovers.

Circle publishes monthly attestation reports from Grant Thornton (a major accounting firm) verifying that reserves match circulating USDC. As of early 2024, Circle held approximately $25 billion in reserves backing 25 billion USDC, composed of:
- 80%+ cash in regulated bank accounts
- Remaining in short-term U.S. Treasury bills

This transparency contrasts sharply with Tether's history. USDT, the largest stablecoin at approximately $90 billion circulation, faced years of criticism about reserve composition and attestation quality. Tether settled with the New York Attorney General in 2021, paying $18.5 million and agreeing to enhanced reporting, after investigations revealed that at times, USDT was backed partially by commercial paper, secured loans, and other assets rather than pure cash equivalents.

The distinction matters enormously. If reserves consist of cash and treasuries, redemption is nearly certain even during market stress. If reserves include riskier assets—corporate debt, Bitcoin, loans to affiliated parties—a bank run could render the stablecoin insolvent, unable to honor redemptions at par.

### Stablecoins as Eurodollars 2.0

Economist Zoltan Pozsar draws direct parallels between stablecoins and the Eurodollar system—offshore dollar deposits beyond Federal Reserve jurisdiction that emerged in the 1960s. Both represent dollar-denominated claims issued by non-U.S. entities, operating outside traditional banking regulation, and serving global demand for dollars.

The Eurodollar market exceeded $10 trillion at its peak, providing dollar funding for international trade and creating what economist Gary Gorton termed "shadow banking"—credit intermediation outside the regulated banking system. The 2008 financial crisis revealed the fragility of this system when money market funds "broke the buck" (falling below $1 net asset value) and Eurodollar funding froze, requiring Federal Reserve intervention.

Stablecoins replicate this structure digitally. USDC issued by Circle (a U.S. company) trades globally; users in Nigeria, Brazil, and China hold dollar-denominated claims without accessing the U.S. banking system. This extends dollar reach while creating claims outside Federal Reserve control.

Former Treasury Secretary Larry Summers notes: "Stablecoins could either reinforce dollar dominance—making dollars more accessible globally—or threaten it by creating dollar-denominated systems beyond U.S. regulatory authority. The outcome depends on how regulation evolves."

## 7.3 Crypto-Collateralized Stablecoins: Overcollateralization and Capital Inefficiency

Fiat-collateralized stablecoins require trust: users must believe issuers maintain adequate reserves and will honor redemptions. For those seeking trustless alternatives, crypto-collateralized stablecoins offer an alternative—backing stablecoins with cryptocurrency held in smart contracts rather than fiat in bank accounts.

### MakerDAO and the DAI Stablecoin

MakerDAO pioneered this model with DAI, a stablecoin backed by cryptocurrency collateral held in Ethereum smart contracts. The mechanism:

1. **Collateral Deposit**: A user deposits $150 worth of ETH into a MakerDAO "vault" (smart contract)
2. **DAI Generation**: The user mints up to $100 in DAI against this collateral (maintaining 150% collateralization ratio)
3. **Interest Accrual**: The position accrues "stability fees"—interest paid in DAI
4. **Repayment**: The user repays DAI plus fees to unlock their ETH collateral
5. **Liquidation**: If ETH price falls such that collateral value drops below 150% of debt, the vault is automatically liquidated—collateral sold to repay debt

The overcollateralization addresses crypto volatility. If ETH falls 25%, collateral value ($112.50) still exceeds debt ($100). Only if ETH falls more than 33% does the system become undercollateralized.

DAI maintains its $1 peg through algorithmic interest rates. If DAI trades below $1 (indicating excess supply), MakerDAO governance increases stability fees—making DAI generation more expensive, reducing supply, and pushing price up. If DAI trades above $1 (indicating excess demand), fees decrease—encouraging DAI creation, increasing supply, and pushing price down.

As of 2024, approximately $5 billion in DAI circulates, backed by over $8 billion in collateral (including ETH, WBTC, USDC, and real-world assets like U.S. treasuries). The system has operated since 2017 without loss of peg for more than brief periods.

### The Capital Efficiency Problem

Crypto-collateralization's fundamental limitation is capital inefficiency. To mint $100 in DAI requires locking $150+ in collateral—a 50%+ haircut on productive capital deployment. This makes sense for individual users seeking leverage (borrowing DAI against ETH to purchase more ETH, creating leveraged long positions) but creates massive inefficiency for the system as a whole.

Compare to traditional banking, where fractional reserve requirements allow banks to create $100 in deposits against perhaps $10 in reserves (90% capital efficiency) rather than $150 (67% capital efficiency). This inefficiency limits crypto-collateralized stablecoins' scalability.

Ethereum researcher Vitalik Buterin observes: "Overcollateralized stablecoins are capital inefficient but trustless. Fiat-collateralized stablecoins are capital efficient but require trusting the issuer. The question is whether we can achieve both—efficiency and trustlessness—through algorithmic mechanisms."

## 7.4 Algorithmic Stablecoins: The Search for Endogenous Stability

The holy grail of stablecoin design is achieving stability without collateral—a purely algorithmic mechanism that maintains peg through supply adjustments responsive to price movements. This would combine capital efficiency (no collateral locked) with trustlessness (no issuer to trust).

Multiple approaches have been attempted:

### Rebase Mechanisms (Ampleforth)

Ampleforth adjusts token supply algorithmically based on price. If AMPL trades at $1.10, the protocol increases all holders' balances by 10%—creating inflationary pressure to push price back to $1. If AMPL trades at $0.90, balances decrease 10%—creating deflationary pressure.

This mechanism faces a fundamental problem: it doesn't maintain peg in terms of purchasing power. If you hold 100 AMPL worth $110 total, a rebase increases your balance to 110 AMPL—but price falls to $1, leaving you with $110 total value. You have more tokens at lower unit price; purchasing power is unchanged. The "stability" is nominal, not real.

### Algorithmic Central Banking (Basis, Terra/Luna)

More sophisticated attempts mimicked central bank operations. Basis (shut down in 2018 before launch due to regulatory concerns) proposed issuing three tokens:
- **Basis**: The stablecoin, targeting $1
- **Bond tokens**: Sold for Basis when price falls below $1, burning Basis to reduce supply
- **Share tokens**: Receive newly minted Basis when price exceeds $1, diluting to increase supply

This replicated central bank open market operations—selling bonds to contract supply, issuing currency to expand supply. The mechanism failed because it relied on confidence: bondholders only purchase bonds if they believe future demand will create enough seigniorage to redeem them. In a death spiral (collapsing demand), bondholders refuse to buy, preventing supply contraction, and peg fails catastrophically.

Terra/Luna demonstrated this failure spectacularly in May 2022. The Terra blockchain issued UST (algorithmic stablecoin) and LUNA (volatile asset). The mechanism:
- If UST < $1, users could burn 1 UST to mint $1 worth of LUNA—reducing UST supply
- If UST > $1, users could burn $1 worth of LUNA to mint 1 UST—increasing UST supply

For years, this maintained peg as arbitrageurs exploited deviations. But the mechanism relied on LUNA maintaining value. When UST began depegging in May 2022—initially due to large UST sales creating downward pressure—the arbitrage mechanism went into reverse:

1. UST falls to $0.95
2. Arbitrageurs burn UST for LUNA, selling LUNA for dollars
3. LUNA price falls due to selling pressure
4. This requires minting more LUNA to back each UST burned
5. More LUNA minting creates more selling pressure
6. LUNA price collapses
7. Confidence evaporates; everyone tries to exit UST simultaneously
8. UST falls to $0.10; LUNA falls to effectively zero
9. $60 billion in value destroyed

Cornell professor Emin Gün Sirer, who warned about Terra's fragility before collapse, explains: "Algorithmic stablecoins without collateral are fundamentally confidence games. They work when everyone believes they work. The moment confidence breaks, there's no hard backstop—just recursive collapse."

### Why Pure Algorithmic Stability Fails

The economic logic is straightforward. A stablecoin promises to maintain $1 value. This promise has value only if credible. Credibility requires either:

1. **Collateral**: Redeemable assets ensuring that at $1, burning stablecoins for collateral is profitable—creating a price floor
2. **Productive backing**: Revenue streams ensuring that at $1, holding the stablecoin generates returns exceeding alternatives—creating demand

Pure algorithmic stablecoins lack both. In a crisis, when everyone tries to exit, there's no floor—just mechanisms that accelerate collapse rather than arresting it. This is identical to fractional reserve banking without deposit insurance or lender of last resort: sustainable during calm but vulnerable to catastrophic bank runs.

As economist JP Koning argues: "Stablecoins are attempting to solve a problem that required centuries of institutional development—creating private money that's stable and widely accepted. Central banks, deposit insurance, and legal tender laws emerged precisely because pure algorithmic solutions to this problem don't exist."

## 7.5 Hybrid Models: The Best of Both Worlds?

Recognizing failures of pure algorithmic models, newer designs combine elements:

### Frax: Fractional-Algorithmic

Frax pioneered a hybrid model—partially collateralized, partially algorithmic. When FRAX is minted:
- User deposits collateral (USDC) worth some fraction (say 85%) of FRAX value
- User provides FXS (Frax Share tokens) worth the remaining fraction (15%)
- FRAX is minted at $1 value

The collateral ratio adjusts algorithmically based on peg stability. If FRAX trades below $1, the ratio increases (more collateral required). If above $1, the ratio decreases (less collateral required).

This creates partial capital efficiency (85% collateralized vs. 150% for DAI) while maintaining a hard collateral backstop (unlike pure algorithmic models). The system has maintained peg through volatile markets, suggesting the hybrid approach offers improvements over extremes.

### Liquity: Immutable, Minimum Governance

Liquity issues LUSD backed by ETH with minimalist design philosophy:
- Fixed 110% minimum collateralization ratio (more capital efficient than DAI's 150%)
- No variable interest rates or governance adjustments
- One-time borrowing fee instead of ongoing interest
- Liquidations trigger at 110% ratio with minimal penalty
- Redemptions against lowest-collateralized vaults maintain peg floor

By minimizing governance (no parameter adjustment), Liquity attempts to create predictability and resistance to capture. The tradeoff is inflexibility—unable to adjust parameters in response to changing market conditions.

Both approaches recognize that pure algorithmic stability is unachievable but explore whether minimal collateral plus algorithmic mechanisms can approximate the capital efficiency of algorithmic models with the safety of collateralized ones.

## 7.6 Reserve Transparency and the Attestation Problem

The critical vulnerability in fiat-collateralized stablecoins is reserve verification. Issuers claim 1:1 backing, but how can users verify this claim? Traditional bank deposits rely on regulatory supervision—examiners audit banks regularly, deposit insurance provides backstop, central banks provide liquidity. Stablecoins operate outside this regulatory perimeter.

Three verification approaches exist:

### Attestations (USDC, USDT)

Accounting firms provide periodic reports confirming that, at a specific date, reserves match liabilities. Circle publishes monthly Grant Thornton attestations. Tether publishes quarterly reports.

This provides limited assurance. Attestations verify point-in-time balances but not continuous maintenance of reserves. An issuer could borrow assets temporarily to pass attestation, then remove them afterward. Attestations also don't verify asset quality—stating reserves exist doesn't prove they're liquid and risk-free.

### Audits (Paxos, BUSD)

Full financial statement audits provide stronger assurance but occur annually rather than monthly and are expensive—limiting their frequency. Paxos (issuer of BUSD and USDP) undergoes monthly attestations plus annual audits.

Even audits face limitations: they verify compliance with accounting standards, not necessarily that assets can be liquidated at face value during market stress. Money market funds held highly-rated commercial paper in 2008 that proved illiquid during crisis, despite passing audits.

### On-Chain Collateral (DAI, LUSD)

Crypto-collateralized stablecoins offer superior transparency: reserves exist in public smart contracts, verifiable by anyone in real-time. Users can independently verify that sufficient collateral backs each DAI without trusting MakerDAO or external auditors.

This transparency trades capital efficiency (overcollateralization) for trustlessness (verifiable reserves). As blockchain adoption increases, some fiat-collateralized issuers are exploring tokenized treasury reserves—holding U.S. treasuries on-chain where holdings become publicly verifiable while maintaining high-quality liquid collateral.

## 7.7 Cross-Border Remittances and Payment Velocity

Stablecoins' most compelling real-world use case is international payments. World Bank data shows global remittances exceeded $831 billion in 2022, with average costs of 6.2% per transaction—over $50 billion in fees annually paid by workers sending money to families.

Traditional remittance costs reflect layered intermediation:
- Sending bank charges wire transfer fee
- Correspondent banks deduct intermediary fees
- Receiving bank charges receiving fee
- Foreign exchange spreads capture 3-5% on currency conversion
- Total time: 3-5 business days

Stablecoin transfers cost under $1 in transaction fees regardless of amount, settle in minutes, and avoid foreign exchange spread (if both parties use dollar stablecoins). A Philippine worker in the U.S. can send $500 to family in Manila by:
1. Converting dollars to USDC ($500 becomes 500 USDC)
2. Sending USDC to family's wallet (costs $0.50 in fees)
3. Family converts USDC to Philippine pesos locally (using local P2P exchange)
4. Total cost: approximately 1% vs. 6.2% traditional ($5 vs. $31)

This use case has driven explosive stablecoin adoption in emerging markets. Chainalysis data shows that countries with currency instability or high remittance flows—Nigeria, Vietnam, Ukraine, Venezuela, Argentina—have among the highest per-capita crypto adoption rates, driven primarily by stablecoin usage.

The geopolitical implications mirror Chapter 2's analysis of currency fragmentation. U.S. sanctions exclude countries from SWIFT, but cannot prevent stablecoin transfers—anyone with internet access can receive USDC. This extends dollar usage globally while undermining U.S. ability to control dollar flows through financial infrastructure.

Former IMF official Eswar Prasad observes: "Stablecoins may accomplish what the IMF's Special Drawing Rights never could—a synthetic global currency accessible to everyone. Ironically, that currency is the dollar, reinforcing rather than replacing dollar dominance."

## 7.8 Stablecoins vs. Bank Deposits: Competing Forms of Money

Economically, stablecoins and bank deposits are functionally similar—both are private money redeemable at par for base money (central bank reserves or currency). The distinction lies in regulation, technology, and backing:

| Dimension | Bank Deposits | Fiat Stablecoins |
|-----------|--------------|------------------|
| Regulation | Heavily regulated banks | Minimal/unclear regulation |
| Insurance | FDIC insured ($250k) | No insurance |
| Reserves | Fractional (10% reserves) | Full reserves (100%) |
| Access | Requires bank account | Requires internet, wallet |
| Speed | 1-3 days (ACH) | Minutes (blockchain) |
| Cost | Variable ($0-30+ for wires) | Low ($0.10-2 per transaction) |
| Yield | 0-5% (savings accounts) | 0% (base stablecoins) |
| Programmability | None | Full (smart contracts) |

This comparison reveals stablecoins as narrow banks—institutions holding 100% reserves backing deposits, avoiding maturity transformation and credit risk. Narrow banking has long been proposed by economists like former IMF Chief Economist Kenneth Rogoff as a safer alternative to fractional reserve banking, but never implemented due to opposition from traditional banks (who profit from maturity transformation).

Stablecoins accomplish narrow banking through technology rather than regulation. They can't offer yield (no maturity transformation or lending) but provide safety and transaction efficiency. For users prioritizing payments over yield, stablecoins dominate deposits.

The competitive threat to banking is profound. If deposits migrate to stablecoins, banks lose funding sources for lending. This dynamic concerns regulators: the Bank for International Settlements' 2022 report warned that stablecoin growth could trigger "narrow banking by stealth," fragmenting credit intermediation.

## 7.9 Yield-Bearing Stablecoins and the Reinvention of Money Markets

Traditional stablecoins pay no yield—holding USDC generates no return. This creates competitive disadvantage versus bank deposits (which pay interest) or money market funds (which hold treasuries and commercial paper yielding 4-5%).

Yield-bearing stablecoins address this by holding yield-generating assets and distributing returns to holders:

### Tokenized Money Market Funds

BlackRock's BUIDL fund holds short-term treasuries on-chain, issuing tokens to investors. Token holders receive treasury yields automatically, achieving money market fund economics with blockchain settlement.

Franklin Templeton's FOBXX operates similarly—a tokenized government money market fund paying yield to token holders. These vehicles are structurally identical to traditional money market funds but settled on blockchain.

### DeFi Native Yields

Protocols like Compound and Aave offer "interest-bearing" versions of stablecoins—cUSDC (Compound USDC) and aUSDC (Aave USDC)—which appreciate continuously as lending interest accrues. A user depositing USDC to Compound receives cUSDC, which increases in redemption value as borrowers pay interest.

Mountain Protocol's USDM and Ondo Finance's USDY take this further—fully backed by short-term treasuries, programmatically distributing yields to holders while maintaining $1 redemption value for the base token.

This creates a dilemma for regulators. If yield-bearing stablecoins are money market funds, they require registration under the Investment Company Act of 1940, limiting issuance and restricting features. If they're something else, regulatory framework is unclear.

The SEC's enforcement action against Coinbase for offering staking services suggests regulators view yield-generation as potentially creating securities. Yet tokenized money market funds from BlackRock and Franklin Templeton operate under traditional fund regulations, suggesting incumbents receive more lenient treatment than crypto-native competitors.

## 7.10 Regulatory Frameworks: The Battle for Stablecoin Governance

Stablecoins' growth has triggered regulatory responses globally, with divergent approaches:

### United States: Fragmentation and Uncertainty

The U.S. lacks comprehensive stablecoin regulation. Multiple agencies claim jurisdiction:
- **SEC**: Claims many stablecoins are securities under Howey
- **CFTC**: Claims some stablecoins are commodities under its purview
- **OCC**: Issued guidance allowing banks to issue stablecoins
- **Federal Reserve**: Concerns about payment system stability and monetary policy transmission
- **Treasury**: Concerns about sanctions evasion and financial stability

Proposed legislation (GENIUS Act, Lummis-Gillibrand) would create federal licensing for stablecoin issuers, require reserves in cash and treasuries, mandate attestations, and restrict algorithmic stablecoins. But partisan gridlock has prevented passage.

This uncertainty drives issuers offshore—Tether operates from Hong Kong, Circle maintains U.S. presence but explores international expansion.

### European Union: MiCA's Comprehensive Framework

The EU's Markets in Crypto-Assets Regulation (MiCA), implemented in 2024, provides detailed stablecoin rules:

**E-Money Tokens (EMTs)**: Stablecoins pegged to single fiat currency
- Require e-money institution or credit institution authorization
- Must hold reserves equivalent to 100% of outstanding tokens
- Reserves segregated from issuer assets, held in high-quality liquid assets
- Mandatory redemption at par on request

**Asset-Referenced Tokens (ARTs)**: Stablecoins backed by baskets of assets
- Require authorization as ART issuer
- Must maintain own funds equal to 2% of reserve assets (capital buffer)
- Enhanced reserve requirements and risk management
- If circulation exceeds €5 billion, additional requirements apply

MiCA provides clarity but imposes costs—compliance requires significant legal and operational investment. Small issuers may find regulatory burden prohibitive, entrenching established players.

### Singapore: Balanced Licensing

Singapore's Monetary Authority regulates stablecoins as "digital payment tokens," requiring:
- Licensing for issuers exceeding certain thresholds
- Reserve requirements in high-quality liquid assets
- Monthly disclosures of reserve composition
- Business continuity planning
- AML/KYC compliance

This approach balances innovation (permitting compliant stablecoins) with stability (ensuring adequate reserves and risk management).

### China: Prohibition and CBDC Alternative

China banned stablecoins outright, viewing them as threats to monetary sovereignty and capital control enforcement. Instead, China developed the digital yuan (e-CNY)—a central bank digital currency providing blockchain-like functionality under state control.

This reflects fundamentally different philosophies: Western jurisdictions attempt to regulate private stablecoins; China eliminates them in favor of state-issued alternatives.

## 7.11 Systemic Risk and the Stablecoin "Bank Run" Problem

The 2023 USDC depeg event illustrated stablecoin systemic risk. When Silicon Valley Bank failed in March 2023, Circle disclosed that $3.3 billion of USDC reserves (approximately 8% of total) were held at SVB and inaccessible during the bank's receivership.

USDC immediately depegged to $0.88 as holders rushed to redeem, fearing insolvency. DeFi protocols using USDC as collateral faced liquidation cascades—positions automatically closed as USDC collateral value fell, creating forced selling that pushed prices down further.

The crisis resolved within days when federal regulators guaranteed all SVB deposits, ensuring Circle would recover its funds. USDC returned to $1, and forced liquidations reversed. But the episode revealed fragility:

**Concentration Risk**: Circle held billions at a single institution, creating unacceptable concentration when that institution failed.

**Contagion**: USDC depeg threatened DeFi protocols using it as collateral, demonstrating interconnection between stablecoins and broader DeFi ecosystem.

**Illiquidity**: Despite being "fully reserved," Circle couldn't instantly convert all reserves to cash during crisis—some assets were trapped at a failed bank.

This parallels traditional banking's fragility. Banks promise redemption at par but hold illiquid assets, creating vulnerability to runs. Deposit insurance and central bank lending arrest runs before they become catastrophic. Stablecoins lack these backstops.

Yale economist Gary Gorton, whose research on money markets presaged the 2008 crisis, warns: "Stablecoins are recreating the vulnerability of early American free banking and Depression-era bank runs. We learned those systems require insurance, capital requirements, and lender of last resort. Stablecoins evade those protections, assuming nothing will go wrong—until it does."

## 7.12 The Integration Path: Stablecoins and the Future of Payments

Despite risks, stablecoin integration into mainstream finance accelerates:

**Payment Networks**: Visa and Mastercard enable USDC settlement, allowing merchants to accept stablecoin payments converted automatically to dollars. PayPal launched PYUSD, a proprietary stablecoin for payments within its ecosystem.

**Banking Partnerships**: Banks like Signature (before failure), Silvergate (before failure), and now JPMorgan enable fiat on/off-ramps, allowing customers to convert deposits to stablecoins seamlessly.

**Cross-Border Rails**: Swift pilots blockchain-based settlement using stablecoins for cross-border payments, potentially reducing settlement time from days to minutes while maintaining correspondent banking relationships.

**Institutional Treasury Management**: Corporations like Tesla hold Bitcoin on balance sheets; others explore holding stablecoins for treasury management, benefiting from instant settlement and programmability while maintaining dollar denomination.

The evolution mirrors how money market funds emerged in the 1970s—initially unregulated competition to bank deposits, eventually subject to SEC regulation after the 2008 crisis revealed systemic risks. Stablecoins likely follow a similar path: rapid growth during regulatory ambiguity, a crisis exposing risks, then comprehensive regulation imposing bank-like requirements.

Former Federal Reserve Chair Ben Bernanke argues: "Stablecoins are a form of private money creation. History teaches that private money works during calm but creates instability during stress unless backed by government insurance or central bank support. We need regulatory frameworks that permit innovation while ensuring stability."

## 7.13 CBDCs vs. Stablecoins: Competition or Coexistence?

Central bank digital currencies (CBDCs) are often positioned as alternatives to stablecoins—government-issued digital money versus private alternatives. Over 100 countries are exploring or piloting CBDCs, with China's digital yuan most advanced.

The competition plays out on several dimensions:

**Trust**: CBDCs carry government backing; stablecoins rely on reserves and issuer credibility. During crisis, CBDC holders face no insolvency risk (governments can print money); stablecoin holders face redemption uncertainty.

**Privacy**: Stablecoins offer pseudonymity (traceable but not directly linked to legal identity); CBDCs could enable government surveillance of all transactions.

**Programmability**: Both support smart contracts and conditional payments. The difference is who controls logic—stablecoin users and DeFi protocols versus CBDC-issuing central banks.

**Accessibility**: Stablecoins require internet and digital wallets but no bank account or government permission. CBDCs might require identity verification, limiting access for unbanked populations.

**Innovation**: Private stablecoins iterate rapidly, experimenting with different designs. CBDCs move slowly, constrained by government bureaucracy and risk aversion.

The likely outcome is coexistence rather than displacement. CBDCs serve as digital base money—settling large transactions between banks and serving as on-ramps from fiat. Stablecoins operate as private money—used for payments, DeFi, and cross-border transactions where speed and programmability matter.

This mirrors how central bank reserves coexist with bank deposits and money market funds today. Central banks provide base money; private institutions create transactional money. CBDCs and stablecoins will likely interact similarly—stablecoins backed partially by CBDC reserves, redeemable for CBDCs, but offering features CBDCs don't provide.

## 7.14 The Paradox: Stablecoins Reinforce Dollar Hegemony

Chapter 2 examined how dollar weaponization drives de-dollarization. Yet stablecoins, operating outside U.S. control, extend dollar adoption globally. This paradox reflects the distinction between dollar the currency versus dollar the payment system.

Countries resist SWIFT and correspondent banking dependence (dollar the payment system) but still demand dollars for transactions and savings (dollar the currency). Stablecoins satisfy this demand—providing dollar exposure without requiring dollar system participation.

A merchant in Nigeria, excluded from dollar banking due to capital controls, can hold USDC and transact globally. A Venezuelan seeking to escape inflation holds Tether rather than bolivars. A Chinese investor evading capital controls moves wealth offshore via stablecoins.

Each use case reinforces dollar's role as unit of account, medium of exchange, and store of value—even as it occurs outside U.S. regulatory reach. This is precisely the Eurodollar dynamic: offshore dollar claims extend dollar dominance while limiting central bank control.

Former Treasury Secretary Robert Rubin observes: "Stablecoins may be the best outcome for U.S. interests—maintaining dollar hegemony while allowing innovation to occur outside domestic financial system. The alternative—prohibiting stablecoins—would drive activity to euro or yuan alternatives, accelerating genuine de-dollarization."

## 7.15 The Future of Stable Value

Stablecoins' explosive growth—from effectively zero in 2017 to $150+ billion in 2024—demonstrates sustained demand for blockchain-native stable assets. That demand will only intensify as DeFi scales, tokenization progresses, and cross-border payments migrate on-chain.

The open questions concern design and governance:

**Will algorithmic stablecoins achieve viability?** The Terra/Luna collapse suggests pure algorithmic stability is impossible, but hybrid models continue evolving. Success would create capital-efficient stable value without centralized issuers.

**Will regulation force stablecoins to become narrow banks?** Requirements for full reserves, insurance, and Fed oversight would ensure stability but eliminate competitive advantages over traditional banking.

**Will CBDCs displace stablecoins?** Government digital currencies offer sovereign backing but lack private innovation's speed and flexibility. Coexistence seems more likely than displacement.

**Will stablecoins fragment into currency blocs?** Currently dollar-dominated, but euro stablecoins (EURS), yuan stablecoins, and synthetic multi-currency baskets could emerge, mirroring geopolitical fragmentation.

What seems certain is that money is being digitized—transformed from physical currency and bank database entries into programmable tokens on blockchain networks. Stablecoins are the vanguard of this transformation.

The question is not whether money becomes programmable but who programs it: central banks through CBDCs, private corporations through stablecoins, or decentralized protocols through algorithmic mechanisms.

The answer will determine the structure of money and payments for generations—shaping economic freedom, surveillance, efficiency, and stability in equal measure.

---

*Chapter Eight will examine automated market makers—the decentralized exchanges that enable permissionless token trading through algorithmic liquidity provision rather than order books.*
