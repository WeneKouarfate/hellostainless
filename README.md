## Stainless plugin use case
### Instructions
- Clone  and publish the specific dotty fork locally:
```
git clone git@github.com:epfl-lara/dotty.git
sbt "scala3-bootstrapped / publishLocal"
```

Please make sure the published compiler appears in `build.SBT` with the same exact version as in `~/ivy2/local/ch.epfl.ch`.

The projects are based on `ch.epfl.lara` scalaOrganization for a specific NIGHTLY version that Metals doesn't support 'from scratch' so we are wiring Metals to our local SBT server for use in SBT. Since Metals rely internally on coursier with hardcoded `org.scala-lang` organization, the required packages must be published locally.

- open an SBT server with the `sbt` command. It should create a `.bsp/bsp.json` file. 
- open VS-Code with Metals and switch build server to SBT. You should see connexion related logs in your SBT console. You can start reviewing `Hello.scala`. You can also get 'normal' stainless output (ASCII emitted TABLE) lookup at Metals's output (Metals in drop list of output tab in VS-Code's bottom panel).

