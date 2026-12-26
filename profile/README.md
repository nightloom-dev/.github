# Nightloom Development

We build web products, backends and on-chain programs, mostly in TypeScript and Rust. We also enter a lot of hackathons, and most of the public code here started at one. Everything below has a live version you can open, except ISY, which we have closed.

## Connect Anything

**1st place, Aurora Intents track, Encode Solana Hackathon 2026**

<a href="https://connect-anything-pi.vercel.app"><img src="https://raw.githubusercontent.com/nightloom-dev/connect_anything/main/apps/web/public/og.png" alt="Connect Anything: any Anchor program, one signature from any EVM chain" width="100%"></a>

Say you have a loan on Solana and your dollars are on Base. Repaying it normally takes a bridge, a second wallet, SOL for fees and several transactions. Here it takes one signature in the wallet you already use.

Connect Anything reads a Solana program's interface, builds the form and fills in the accounts, test-runs the call on a fork of mainnet, and sends it through Aurora Intents Connect. Nobody has to write an integration for each program. In November we ran it with real money: [paid from Base, debt repaid on Solana mainnet](https://solscan.io/tx/527YM2v3na5QC3ZiE7vvv8i5L83p2Yp7JZcaCdF1BAbQ272oKnrGqim3HbnTciUggTbE1fV63w9YtRb1mNy3owgC). We are still building it, now in the Encode x Solana Accelerator.

[Try it](https://connect-anything-pi.vercel.app) · [Code](https://github.com/nightloom-dev/connect_anything)

## ISY

ISY reviews the session behind a pull request written by an AI agent. It picks up the transcript from Claude Code, Codex or Kimi, matches it to the pull request, and leaves one comment about things the diff doesn't show: a fix nobody ran, a test edited until it passed, an approach dropped halfway.

The model only suggests findings. Ordinary code decides which of them are strong enough to publish, and a clean pull request gets a short summary.

We ran it as a hosted service until December 2026. The service is closed, but [the code is open under MIT](https://github.com/nightloom-dev/ISY-app) and runs on your own server.

## More hackathon projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://crossfeed-three.vercel.app"><img src="https://raw.githubusercontent.com/nightloom-dev/Crossfeed/main/docs/screenshots/home.png" alt="Crossfeed home page" width="100%"></a>
<p><b><a href="https://github.com/nightloom-dev/Crossfeed">Crossfeed</a></b><br>
A hedged position can be healthy as a whole and still get liquidated on one side. This Solana program holds both sides and moves USDC between them in one transaction. Live on mainnet, not audited.</p>
<p><i>Solana Perps and Prediction Markets hackathon</i></p>
</td>
<td width="50%" valign="top">
<a href="https://framemesh.nightloom-dev.com"><img src="https://raw.githubusercontent.com/nightloom-dev/framemesh/main/docs/assets/landing.png" alt="FrameMesh home page" width="100%"></a>
<p><b><a href="https://github.com/nightloom-dev/framemesh">FrameMesh</a></b><br>
Blender rendering where every frame is a separate payment. The frame arrives encrypted and paying for it reveals the key, so a bad worker can cost you one frame at most. Runs on testnet, with our own workers for now.</p>
<p><i>Fiber Network hackathon</i></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://scry-rouge.vercel.app"><img src="https://raw.githubusercontent.com/nightloom-dev/scry/main/docs/screenshots/landing-hero.png" alt="SCRY home page" width="100%"></a>
<p><b><a href="https://github.com/nightloom-dev/scry">SCRY</a></b><br>
An Android app that checks Solana tokens. Select an address or a ticker in Telegram or X, and in a few seconds you see whether it looks clean or dangerous, and why.</p>
<p><i>CoinGecko x Superteam hackathon</i></p>
</td>
<td width="50%" valign="top">
<a href="https://cordon-web-beryl.vercel.app"><img src="https://raw.githubusercontent.com/nightloom-dev/Cordon/main/docs/screenshots/landing.png" alt="Cordon home page" width="100%"></a>
<p><b><a href="https://github.com/nightloom-dev/Cordon">Cordon</a></b><br>
Spending limits for AI agents. A payment needs two signatures: the agent has one key, and the co-signer adds the second only within limits you set. A stolen agent key moves nothing. Runs on testnet.</p>
<p><i>Concordium Trusted Agents hackathon</i></p>
</td>
</tr>
</table>

Also from this December: [openui-rive](https://github.com/nightloom-dev/openui-rive) draws an AI's answer as a live interface in any Rive design ([open it](https://nightloom-dev.github.io/openui-rive/landing/)). [THINICE](https://github.com/nightloom-dev/thinice) shows how much you would really get back from a Sui token before you buy it ([open it](https://thinice-nine.vercel.app)). [Ledge](https://github.com/nightloom-dev/ledge) is a coin pusher whose physics runs inside a Solana program ([play](https://nightloom-dev.github.io/ledge/)).

## Work with us

[Naezo](https://github.com/0xNaezo) does the Rust and Solana side and has merged patches in [Agave](https://github.com/anza-xyz/agave/pull/17033) and [rustc](https://github.com/rust-lang/rust/pull/166346). [unwinned](https://github.com/unwinned) does the TypeScript side: web apps, APIs, bots and integrations.

We take client projects directly and as a white-label team for agencies. Write to [unwinned@nightloom-dev.com](mailto:unwinned@nightloom-dev.com) and tell us what you need built. More about us is at [nightloom-dev.com](https://nightloom-dev.com).
