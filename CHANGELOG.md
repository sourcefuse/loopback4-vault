## Release [v11.0.0](https://github.com/sourcefuse/loopback4-vault/compare/v10.0.0..v11.0.0) December 28, 2026
Welcome to the December 28, 2026 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-vault/issues/) :- [fix(deps): move to @sourceloop/core 22 and loopback 8 to fix mongodb cve ](https://github.com/sourcefuse/loopback4-vault/commit/f8b3f552937899f830248e6df0b1fbcddb3605ba) was commited on December 28, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - - mongodb 3.7.4 is affected by CVE-2026-126837. it came in through the rate
      
      - limiter in
      
      -  @sourceloop/core 20, and core 22 brings one that uses mongodb 7
      
      - - core 22 needs loopback 8, so @loopback/core 8, boot 9 and rest 16 move with
      
      - it
      
      - - override @loopback/core to our own version, because boot 9 and rest 16 still
      
      - declare a
      
      -  peer on core 7 and npm install fails without it
      
      - - relock cross-spawn and ws for their open cves
      
      - GH-228
      
      - BREAKING CHANGE: requires LoopBack 8 (@loopback/core 8) and @sourceloop/core
      
      - 22.
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v10.0.0](https://github.com/sourcefuse/loopback4-vault/compare/v9.0.0..v10.0.0) December 14, 2026
Welcome to the December 14, 2026 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-vault/issues/) :- [chore(deps): compile with typescript 7 and support node 26 ](https://github.com/sourcefuse/loopback4-vault/commit/a2882b9bb8d6d9afaf7a79b26e4822e2b35f0d47) was commited on December 8, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - move dev tooling to @loopback/build 13, eslint-config 17, testlab 9,
      
      - @types/node 22 and typescript-eslint ~8.72.2. lb-tsc compiles with typescript 7
      
      - (@typescript/native) and typescript is aliased to the typescript 6 api for
      
      - eslint.
      
      - add node 26 to engines and the ci matrix. runtime stays on loopback 7.
      
      - add src/release_notes/ to .eslintignore, since typescript-eslint 8 fails to
      
      - parse js files outside the ts project. no source changes.
      
      - GH-222
      
      - BREAKING CHANGE: Yes
      
  
  - [](https://github.com/sourcefuse/loopback4-vault/issues/) :- [fix(deps): bump node-forge to 1.4.3 and patch high/critical vulnerabilities ](https://github.com/sourcefuse/loopback4-vault/commit/d4d633f1cb62a273a1deaf630229ecc2864853c5) was commited on November 12, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - * fix(deps): bump node-forge to 1.4.3 and patch high/critical vulnerabilities
      
      - - bump node-forge to 1.4.3 for CVE-2026-125335 via npm audit fix
      
      - - add an override pinning axios to 1.21.1
      
      - - add an override for rate-limit-mongo &gt; underscore
      
      - - scope openapi-typescript &gt; undici to ^6.29.1
      
      - - pin postman-request to 2.88.1-postman.49
      
      - GH-217
      
      - * fix(deps): sync package-lock for npm ci in ci
      
      - - regenerate package-lock with npm 10 so nested optional entries under inquirer
      
      - stay in the lock
      
      - - fixes npm ci failing on the CI runners with missing @types/node and
      
      - undici-types entries
      
  
  - [](https://github.com/sourcefuse/loopback4-vault/issues/202) :- [fix(ci-cd): bump github actions to node 24 runtimes ](https://github.com/sourcefuse/loopback4-vault/commit/eee7b679e40b6405ca04f82e59fd9f7407ceff66) was commited on August 19, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - - bump actions/checkout from v4 to v5 in main.yaml, release.yaml,
      
      - sync-docs.yaml
      
      -  and trivy.yaml
      
      - - bump actions/setup-node from v4 to v5 in main.yaml and release.yaml
      
      - - set node-version from &#39;22&#39; to &#39;24&#39; in release.yaml
      
      - - drop the stale &#34;UPDATED to v4&#34; comment on the setup-node step in release.yaml
      
      - - leave the main.yaml test matrix at [&#39;22&#39;, &#39;24&#39;] to keep the range that
      
      -  engines.node declares
      
      - - leave the SHA-pinned aquasecurity/trivy-action in trivy.yaml unchanged
      
      - actions/checkout@v4 and actions/setup-node@v4 declare using: node20, which 
      
      - triggers the &#34;Node.js 20 is deprecated&#34; annotation on every workflow run. The 
      
      - v5 majors of both declare using: node24. Node 24 is already a supported runtime 
      
      - per the &#34;22 || 24&#34; engines range in package.json.
      
      - GH-202
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.0](https://github.com/sourcefuse/loopback4-vault/compare/v8.1.0..v9.0.0) June 16, 2026
Welcome to the June 16, 2026 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-vault/issues/192) :- [refactor(chore): remove Node js 20 support ](https://github.com/sourcefuse/loopback4-vault/commit/bd59fe546c4f2f8bd6151f0acb1b91f746398ec6) was commited on June 16, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - remove Node js 20 support
      
      - BREAKING CHANGE: yes
      
      - GH-192
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.1.0](https://github.com/sourcefuse/loopback4-vault/compare/v8.0.0..v8.1.0) April 21, 2026
Welcome to the April 21, 2026 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-vault/issues/188) :- [chore(deps): resolving package release issues ](https://github.com/sourcefuse/loopback4-vault/commit/37a66b77ed38d13d2bfbc46facf20c3dfe3ebb1f) was commited on April 21, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - resolving package release issues
      
      - GH-188
      
  
  - [](https://github.com/sourcefuse/loopback4-vault/issues/) :- [chore(deps): upgrade project dependencies to latest versions ](https://github.com/sourcefuse/loopback4-vault/commit/66216aae521332bb19cdbfe2bdd377f2dc341821) was commited on April 21, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - * chore(deps): upgrade project dependencies to latest versions
      
      - upgrade project dependencies to latest versions
      
      - GH-183
      
      - * chore(deps): upgraded to latest dependencies, comment resolved
      
      - * chore(ci-cd): Modify npm ci command to ignore scripts
      
      - * chore(ci-cd): Change npm install to npm ci in release workflow
      
      - ---------
      
      - Co-authored-by: Vinay Gupta &lt;vinay.gupta@sourcefuse.com&gt; Co-authored-by:
      
      - yeshamavani &lt;83634146+yeshamavani@users.noreply.github.com&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-vault/issues/) :- [refactor(chore): fix audit vulnerability ](https://github.com/sourcefuse/loopback4-vault/commit/f5123af3b7c3e2227672ff5a24ec8dd88c27e373) was commited on December 16, 2025 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - Co-authored-by: Piyush Singh Gaur &lt;piyush.singh@Piyush-SFIN1664.local&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-vault/issues/158) :- [chore(ci-cd): trusted publisher ](https://github.com/sourcefuse/loopback4-vault/commit/3151bc95bdeabcddc864bdb588aab538ae72bdee) was commited on October 28, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - oidc supported
      
      - GH-158
      
  
  - [](https://github.com/sourcefuse/loopback4-vault/issues/) :- [feat(ci-cd): add trivy scan ](https://github.com/sourcefuse/loopback4-vault/commit/8033e4ba918802059a7946b7604a8ca9a7ffac40) was commited on October 27, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - add trivy scan and fix sonarqube issues
      
      - GH-155
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.0.0](https://github.com/sourcefuse/loopback4-vault/compare/v7.0.3..v8.0.0) September 8, 2025
Welcome to the September 8, 2025 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-vault/issues/) :- [refactor(chore): node and loopback packages version upgrade ](https://github.com/sourcefuse/loopback4-vault/commit/bc9248ff1b38948218ed0f9563b9d74fa0dae87e) was commited on September 8, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - node and loopback packages version upgrade
      
      - BREAKING CHANGE: yes
      
      - GH-153
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.3](https://github.com/sourcefuse/loopback4-vault/compare/v7.0.2..v7.0.3) December 13, 2024
Welcome to the December 13, 2024 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-vault/issues/) :- [chore(deps): version update ](https://github.com/sourcefuse/loopback4-vault/commit/6b414e67bca82e5c72c29a0a75bdad1c7da3c0b2) was commited on December 13, 2024 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - version update
      
      -  gh-0
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.2](https://github.com/sourcefuse/loopback4-vault/compare/v7.0.1..v7.0.2) June 4, 2024
Welcome to the June 4, 2024 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version updates](https://github.com/sourcefuse/loopback4-vault/issues/117) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-vault/commit/9b1f1b0a2fb89de1af92953b2017a350b5c14817) was commited on June 4, 2024 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version updates
      
      -  GH-117
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.1](https://github.com/sourcefuse/loopback4-vault/compare/v7.0.0..v7.0.1) May 15, 2024
Welcome to the May 15, 2024 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [Generate Changelog](https://github.com/sourcefuse/loopback4-vault/issues/115) :- [fix(ci-cd): add changelog generation step ](https://github.com/sourcefuse/loopback4-vault/commit/8a27ada91d3d6958bf316edbf871ef6f6483a45c) was commited on May 15, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - * fix(ci-cd): add changelog generation step
      
      -  add the missing ci checks for pr
      
      -  GH-115
      
      - * fix(ci-cd): update remote origin url
      
      -  rectify the remote origin url in release workflow
      
      -  GH-115
      
  
  - [Copy the Readme to root as well ](https://github.com/sourcefuse/loopback4-vault/issues/113) :- [docs(chore): copy the Readme to root as well ](https://github.com/sourcefuse/loopback4-vault/commit/b198e5191eb1cb52a128ea2698a78289eb0a083c) was commited on May 13, 2024 by [arpit1503khanna](mailto:108673359+arpit1503khanna@users.noreply.github.com)
    
      - copy the Readme to root as well
      
      -  GH-113
      
  
  - [](https://github.com/sourcefuse/loopback4-vault/issues/00) :- [chore(ci-cd): update readme path in sync docs action ](https://github.com/sourcefuse/loopback4-vault/commit/9773cf7ab7e8f4e1ba1b72625dee4110873c962e) was commited on March 14, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - since readme moved to docs folder
      
      -  GH-00
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.0.1](https://github.com/sourcefuse/loopback4-vault/compare/v5.0.0..v5.0.1) July 14, 2023
Welcome to the July 14, 2023 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-vault/issues/0) :- [](https://github.com/sourcefuse/loopback4-vault/commit/ce4586a1212842fe17682f4d18cce056f6445104) was commited on July 14, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - Closes #69
      
      - GH-0
      
  
  - [loopback version updates](https://github.com/sourcefuse/loopback4-vault/issues/70) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-vault/commit/5f00640ed6c7a7ac6b94b5d34cb19add021ad0e6) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - * chore(deps): loopback version updates
      
      -  loopback version updates
      
      -  GH-70
      
      - * chore(deps): loopback version update
      
      -  loopback version update
      
      -  GH-70
      
  
  - [Add ARC Branding in README](https://github.com/sourcefuse/loopback4-vault/issues/72) :- [docs(chore): add arc branding ](https://github.com/sourcefuse/loopback4-vault/commit/3b9f390ad6c13f3811c76d4c50b6e59fc62ae8b6) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - * docs(chore): add arc branding
      
      -  add arc branding
      
      -  GH-72
      
      - * docs(chore): add arc branding
      
      -  add arc branding
      
      -  GH-72
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.0.0](https://github.com/sourcefuse/loopback4-vault/compare/v4.2.2..v5.0.0) June 7, 2023
Welcome to the June 7, 2023 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [Loopback version update](https://github.com/sourcefuse/loopback4-vault/issues/60) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-vault/commit/5d37a39aed931e1c7894b582e48677112e4c47fc) was commited on June 1, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - * chore(deps): loopback version update
      
      -  loopback version update
      
      -  GH-60
      
      - * chore(deps): loopback version update
      
      -  Loopback version update
      
      -  GH-60
      
  
  - [Remove support for node v14](https://github.com/sourcefuse/loopback4-vault/issues/64) :- [feat(chore): remove support for node v14,v12,v10 ](https://github.com/sourcefuse/loopback4-vault/commit/ca0049e5e142ec737cedf7de11a997f82cbcde34) was commited on May 11, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - Version 14, v12, v10 of Nodejs reached its end of life
      
      -  BREAKING CHANGE:
      
      - End of life of node v14, node v12 and node v10
      
      -  GH-64
      
  
  - [License and Copyright Headers’ Year Upgradation](https://github.com/sourcefuse/loopback4-vault/issues/62) :- [chore(maintenance): update license and copyright headers ](https://github.com/sourcefuse/loopback4-vault/commit/db603625bbe933eba74998ca36e458ff06c0b77e) was commited on May 4, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - to reflect the year change
      
      -  GH-62
      
  
  - [Fix Sonar Quality Gate](https://github.com/sourcefuse/loopback4-vault/issues/52) :- [fix(chore): fix sonar code smells ](https://github.com/sourcefuse/loopback4-vault/commit/74056629f1429d4b019b8bb20e51aa69d0ec260a) was commited on April 19, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - resolves sonar code smells to improve quality gate
      
      -  GH-52
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v4.2.2](https://github.com/sourcefuse/loopback4-vault/compare/v4.2.1..v4.2.2) March 13, 2023
Welcome to the March 13, 2023 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version update](https://github.com/sourcefuse/loopback4-vault/issues/57) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-vault/commit/2d1d83fda71dc064bc4cde48a26a514c7714ad07) was commited on March 13, 2023 by [Gautam Agarwal](mailto:108651274+gautam23-sf@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-57
      
  
  - [Stale Bot missing in the repository](https://github.com/sourcefuse/loopback4-vault/issues/55) :- [chore(chore): add github stale bot ](https://github.com/sourcefuse/loopback4-vault/commit/ed89673ec5b18e964e92547f010f03c1a03b7e75) was commited on March 10, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Added stale.yml file to configure stale options
      
      -  GH-55
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v4.2.1](https://github.com/sourcefuse/loopback4-vault/compare/v4.2.0..v4.2.1) February 20, 2023
Welcome to the February 20, 2023 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [Correct the changelog Format](https://github.com/sourcefuse/loopback4-vault/issues/53) :- [fix(chore): correct the changelog format ](https://github.com/sourcefuse/loopback4-vault/commit/384255541a5583367370f175e22efff58a9f0f68) was commited on February 20, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - now issue description will be visible
      
      -  GH-53
      
  
  - [Package Update : loopback4-vault](https://github.com/sourcefuse/loopback4-vault/issues/50) :- [fix(chore): remove all current vulnerability of loopback4-vault ](https://github.com/sourcefuse/loopback4-vault/commit/559a0543d1cf00d23cfbb65b72204b3044ae8b66) was commited on February 20, 2023 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - remove all current vulnerability of loopback4-vault
      
      -  GH-50
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v4.2.0](https://github.com/sourcefuse/loopback4-vault/compare/v4.1.4..v4.2.0) January 11, 2023
Welcome to the January 11, 2023 release of @sourceloop/vault. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-vault/issues/-46) :- [fix(deps): remove vulnerabilities ](https://github.com/sourcefuse/loopback4-vault/commit/5a198e302e0e7ab5daa8c249693cf52f0aef1d7a) was commited on January 11, 2023 by [Surbhi Sharma](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - added overrides to remove vulnerabilities
      
      -  GH-46
      
  
  - [](https://github.com/sourcefuse/loopback4-vault/issues/-44) :- [feat(chore): generate detailed and informative changelog ](https://github.com/sourcefuse/loopback4-vault/commit/c334b76f72a3fbda649d50e1652cb1c98794f0a0) was commited on January 11, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Using Customizable npm package to generate changelog
      
      -  GH-44
      
  
  - [](https://github.com/sourcefuse/loopback4-vault/issues/-42) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-vault/commit/67e190326674dc7fbb3ca3757eaeba7337bb0b4e) was commited on January 10, 2023 by [Surbhi Sharma](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - Updated version of the lb4 dependencies to the latest
      
      -  GH-42
      
  
Clink on the above links to understand the changes in detail.
  ___

## [4.1.4](https://github.com/sourcefuse/loopback4-vault/compare/v4.1.3...v4.1.4) (2022-12-05)

## [4.1.3](https://github.com/sourcefuse/loopback4-vault/compare/v4.1.2...v4.1.3) (2022-10-31)

## [4.1.2](https://github.com/sourcefuse/loopback4-vault/compare/v4.1.1...v4.1.2) (2022-09-09)

## [4.1.1](https://github.com/sourcefuse/loopback4-vault/compare/v4.1.0...v4.1.1) (2022-06-17)

# [4.1.0](https://github.com/sourcefuse/loopback4-vault/compare/v4.0.3...v4.1.0) (2022-05-26)


### Bug Fixes

* **deps:** remove vulnerabilities ([#28](https://github.com/sourcefuse/loopback4-vault/issues/28)) ([c264c17](https://github.com/sourcefuse/loopback4-vault/commit/c264c17c4889012f51616f2590044030d4ab0b7f)), closes [#27](https://github.com/sourcefuse/loopback4-vault/issues/27)


### Features

* **ci-cd:** semantic release ([#16](https://github.com/sourcefuse/loopback4-vault/issues/16)) ([0154474](https://github.com/sourcefuse/loopback4-vault/commit/0154474353f02d2141b006c9d2b07c918bc32634)), closes [#15](https://github.com/sourcefuse/loopback4-vault/issues/15) [#15](https://github.com/sourcefuse/loopback4-vault/issues/15)