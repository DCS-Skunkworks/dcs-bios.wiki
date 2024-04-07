<details>
<summary><b>DCS Unified 2.9.3</b></summary>

```DCS-BIOS v0.8.0```

DCS Offical Changelog : [2.9.3.51704](https://www.digitalcombatsimulator.com/en/news/changelog/stable/2.9.3.51704/) <br>

DCS-BIOS core code has been almost 100% refactored which means that it is easier to maintain. The folder structure is now clearer. This has been done by @charliefoxtwo.<br>
There are new name rules set for a control's identifier, it must be <i>alphanumeric</i>, <i>uppercase</i> and words are separated by <i>underscore</i>. The name <i>must start with a letter</i>.<br>
<b>FLAPS_SWITCH</b> is valid<br>
<b>FLAPS-Switch</b> is invalid<br>
<b>1ST_RADIO_BUTTON</b> is invalid<br>

Release cycle will be :<br>
- Nightly build<br>
- Weekly release (<i>when there are pending changes</i>)<br>

<br>Add addresses header by @maciekish in https://github.com/DCS-Skunkworks/dcs-bios/pull/177
<br>Fix for the "attempt to concatenate local 'identifier' (a nil value)" issue by @maciekish in https://github.com/DCS-Skunkworks/dcs-bios/pull/180
<br>Add missing Huey descriptions by @emcek in https://github.com/DCS-Skunkworks/dcs-bios/pull/181
<br>Mi-8MT Frequency parts concatenated to satisfy lua syntax inspection by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/208
<br>A-10C Fixes to syntax, wrong arguments number to function fixed by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/209
<br>Mi24p syntax change by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/207
<br>F-16C bitoper function by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/206
<br>AH-64D Added nil check and made global local. by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/205
<br>This file includes DCS API definitions  by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/199
<br>JF-17 null replaced with nil, global var made local by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/204
<br>F-15E, made global vars local by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/203
<br>CommonData Global vars made local where possible by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/202
<br>F/A-18C local function ValueConvert, variable final_value made local. by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/200
<br>CommonData, FC3 global vars made local in  by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/201
<br>SA432 Global vars made local by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/210
<br>New v Nr. after change by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/211
<br>CommonData : Global vars made local by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/212
<br>P-51 - fix for #198 by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/213
<br>Fix for #187 and half #188 by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/214
<br>A-4E - naming fixes by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/215
<br>API definitions file. by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/217
<br>Add stylua vscode configuration and github workflow by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/216
<br>#114 Hack around missing EGI1 page by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/218
<br>#120 special case CDU WIND1 and WNDEDIT1 by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/222
<br>#151 Fix simshaker incompatibility by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/220
<br>F-15 - fix for #188 and #223 by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/225
<br>Moved json source files to own folder by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/224
<br>Update README.adoc by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/226
<br>Change names to DCSSKUNKWORKS by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/227
<br>Delete donation link from README.adoc by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/228
<br>Delete FUNDING.yml by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/229
<br>Refactor protocol_io by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/189
<br>Add unit testing framework by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/230
<br>Add action to auto-release commits to master by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/232
<br>New VersionNr for luas by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/233
<br>F-15E - Fix for 2 Switches #223 by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/234
<br>Release each day at 22.00 by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/235
<br>Added two scripts to log and replay com-port data for easier hardware testing by @maciekish in https://github.com/DCS-Skunkworks/dcs-bios/pull/231
<br>Aircraft module code refactoring by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/197
<br>Add Fundings back by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/237
<br>Update FUNDING.yml by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/238
<br>Update README.adoc by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/239
<br>Create SECURITY.md by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/242
<br>line width set to 300 by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/243
<br>Consolidate LoGetAircraftDrawArgumentValue calls by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/241
<br>line width 300 by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/244
<br>Enable CI workflows on pull requests by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/245
<br>Fix stylua checks by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/246
<br>Add comprehensive control input/output testing by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/247
<br>Migrate I-16 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/249
<br>Improved duplicate identifier tests by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/253
<br>Migrate Christen Eagle II to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/250
<br>Migrate MiG-15 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/251
<br>Migrate Spitfire to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/252
<br>Add Gated Indicator Light control by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/254
<br>Migrate String control by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/255
<br>Migrate A-29B to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/256
<br>#258 Fix MiG-15 duplicate control identifiers by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/259
<br>Require tests to pass before running nightly release by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/260
<br>Local dcs-bios compile by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/257
<br>Migrate FW-190-A8 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/262
<br>Migrate Alphajet to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/263
<br>Migrate Yak-52 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/264
<br>Disabled checks on luaunit.lua by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/265
<br>#248 Remove broken ACCELEROMETER_VALUE and add gauge value controls by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/261
<br>Enable compile without DCS by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/269
<br>Migrate F-22A to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/270
<br>Migrate VNAO Room to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/272
<br>Migrate MiG-19P to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/273
<br>Migrate CommonData to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/271
<br>Migrate Bf-109K-4 to use Module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/266
<br>Migrate FW-190D9 to Module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/267
<br>MetadataEnd migrated to Module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/274
<br>MetadataStart migrate to Module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/275
<br>Edit tests to allow identifiers with leading underscores by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/278
<br>Migrate P-47D to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/279
<br>Migrate NS430 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/281
<br>Migrate Edge540 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/280
<br>Migrate AH-6J to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/282
<br>Don't export MetadataStart/End with any modules by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/283
<br>Migrate VNAO T-45 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/284
<br>Convert DigitalDisplay and TextDisplay to modules by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/286
<br>Migrate SuperCarrier to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/285
<br>Sort AircraftTest.lua by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/287
<br>Archive hercules by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/288
<br>#120 Fix missing information on wind page by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/236
<br>define8BitFloatFromGetter tests added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/291
<br>FC3 migration to Module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/276
<br>Optimize Addresses.h generation and fix incorrect addresses for certain output types like DcsBios::LED by @maciekish in https://github.com/DCS-Skunkworks/dcs-bios/pull/240
<br>Adds support for CI workflows to be run as part of merge queue builds by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/300
<br>Migrate F-14 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/289
<br>Migrate UH-1H to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/293
<br>Migrate MiG21-Bis to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/294
<br>Migrate Mi-24P to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/295
<br>Migrate L-39 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/296
<br>Migrate F-86F Sabre to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/297
<br>Migrate C-101 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/298
<br>Convert ProtocolIO to lua module by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/299
<br>Update README.adoc by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/301
<br>Update README.adoc by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/302
<br>Update README.adoc by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/303
<br>Update README.adoc by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/304
<br>Update README.adoc by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/305
<br>Added message to nightly build by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/306
<br>#50 Right-align IFEI fuel text by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/219
<br>Define variable step tumb by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/308
<br>renamed old archived mod plane folder by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/309
<br>Move old format plane lua files to new folder by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/307
<br>Added Logger.lua module and removed old log function by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/310
<br>Migrate AJS-37 Viggen to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/311
<br>Migrate F-5E-3 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/315
<br>Migrate Mi-8MTV to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/316
<br>Convert AircraftList.lua to lua module by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/312
<br>Created archive folder under DCS-BIOS by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/318
<br>Generate Addresses.h during local compile by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/327
<br>Create JSONHelper.lua by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/325
<br>Function module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/324
<br>Global Logg name change by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/332
<br>DCS API correct from string[] to string by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/333
<br>AH-64D migrated to Module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/319
<br>AV8BNA migration to Module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/323
<br>Fix viggen control bugs by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/328
<br>Update AH-64D.lua by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/334
<br>Update AH-64D.lua by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/335
<br>Migrate MB-339 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/314
<br>Migrate JF-17 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/329
<br>Ka-50 migration, ready for review by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/326
<br>Add additional input support for defineToggleSwitchToggleOnly by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/336
<br>Correct documentation in Functions by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/337
<br>Simplify nil state functions by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/339
<br>Switch to Functions.nil_state_to_int_flag in apache by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/340
<br>Switch to using addExportHook in Harrier by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/341
<br>Update generated files by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/338
<br>remove dofile on Functions.lua in BIOS by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/346
<br>F-15 migration to module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/343
<br>Added singleton Log module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/344
<br>Revert "F-15 migration to module" by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/347
<br>Make parse_indication non-nullable by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/342
<br>F15 new pr migration to module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/349
<br>Consolidate numeric gauge value creation by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/348
<br>Mock Log module added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/351
<br>Consolidate parse_indication logic by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/352
<br>Update Output fields for new Addresses.h format by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/353
<br>Fix documentation for defineVariableStepTumb by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/354
<br>The JSON for the Ka-50 by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/357
<br>F-5E-3 JSON files by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/358
<br>MH-60R migrated to module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/356
<br>Move DigitalDisplay, TextDisplay to new folder by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/359
<br>Update Module.exportHooks type documentation by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/361
<br>export_hook() => export_hook(MockDevice:new(0)) by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/363
<br>Functions.pad_left made snake case by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/364
<br>Adjust range of AH-64D vibration readouts by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/365
<br>#366 Fix Viggen missile select not working by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/367
<br>#368 Remove duplicate Bf-109 control by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/369
<br>#370 Fix incorrect SAI output ranges by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/371
<br>Assert all length-2 arrays are of the expected length by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/372
<br>Fix ranges on I-16 compass and shake gauge values by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/376
<br>#377 Fix range on KA-50 HSI_COURSE_CNT_100_10 by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/378
<br>Migrate Mosquito to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/379
<br>M-2000C migration by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/360
<br>removed @func by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/382
<br>Logger module now has timestamp, debug, info, warn, error, fatal by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/380
<br>#383 Migrate some broken Mosquito controls off of define3PosMossi by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/384
<br>#387 Fix some MiG-15bis values out of range by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/388
<br>Comment out unused controls in Spitfire by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/390
<br>Check if values are close to 0 before floor by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/392
<br>Migrate F/A-18C to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/355
<br>add modified rounding function used in M-2000C to Module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/381
<br>Extract core state machine to lua module by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/362
<br>Small fixes to Logger, @func removed and level missing in log() by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/393
<br>Add debug name to MemoryMapEntry by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/385
<br>Add control for setting radio frequencies by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/395
<br>Add readonly and read/write radio controls by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/397
<br>AH-64D : Added 5 radio controls by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/399
<br>Apache changed files JSON and header by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/401
<br>AV8BNA : Added two radio controls by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/400
<br>Fix incorrect function name in F18 causing crash by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/404
<br>Migrate A-10C to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/403
<br>HOR_CAGE limit modified according to observed values by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/405
<br>FW-190D9 : HOR_CAGE set to { 0.5, 1.0 } by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/406
<br>FW-190A8 HOR_CAGE lower limit changed by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/407
<br>Bf 109 k 4 radio control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/409
<br>Yak-52 Radio control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/435
<br>SpitfireLFMkIX Radio control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/433
<br>UH-1H Radio controls added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/434
<br>MiG-21bis Radio Control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/429
<br>P-51D Radio control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/432
<br>Mosquito Radio controls added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/430
<br>MiG-19P Radio control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/428
<br>Mi-8MT Radio controls added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/423
<br>M-2000C Radio controls added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/422
<br>P-47D Radio control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/431
<br>MiG-15bis Radio control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/427
<br>Mi-24P Added radio controls by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/425
<br>Ka-50 / III Radio controls added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/420
<br>L-39 Radio control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/421
<br>JF-17 Radio controls added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/418
<br>FW-190D9 Radio control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/419
<br>FW-190A8 Radio control added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/417
<br>F/A-18C Radio controls added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/415
<br>Fix radio frequencies sometimes having +0.001 by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/402
<br>C-101 radio controls added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/410
<br>F-14 Activated radio controls UHF VUHF by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/411
<br>MemoryAllocation:setValue min epsilon changed from 0.001 to 0.01 by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/414
<br>F-15E Radio controls added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/416
<br>Make TextDisplay and DigitalDisplay local by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/437
<br>MB-339 Radio controls added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/424
<br>F-16A moved to mods in AircraftList.lua by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/439
<br>Mi-8MT JADRO frequency corrected. by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/440
<br>FW-190A8 HOR_CAGE lower limit reverted back to 0.511 by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/441
<br>NS-430 modified by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/408
<br>Improve value out of range logging by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/436
<br>Use full module paths on require by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/438
<br>jsonp files in own folder, removed DCSFP user guide from docs by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/443
<br>Remove old commented-out A-10 code by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/444
<br>Move global BIOSdevMode to BIOSConfig by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/445
<br>Remove unused code from Protocol.lua by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/447
<br>Move all JSON write calls to JSONHelper by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/448
<br>#449 Add description for KA-50 custom LED outputs by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/451
<br>Convert Protocol to lua module by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/453
<br>#450 Throw if nil has been provided for non-nullable data elements by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/452
<br>License file renamed by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/455
<br>bars added, text slightly modified by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/456
<br>Created README.md, deleted adoc version by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/457
<br>license link fixed in readme by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/458
<br>Update README.md by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/459
<br>Make Lua LS ignore old format modules by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/460
<br>Remove unused address constants from json files by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/454
<br>Open Beta Patch updates by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/462
<br>Open Beta Patch updates by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/464
<br>Update generated files by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/465
<br>NS430, making controls work again by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/461
<br>NS430 debug logging removed by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/466
<br>SA342 migration to Module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/467
<br>Fix not owning NS430 causing crash by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/472
<br>FW-190A8 - Fix for #470 & #471 by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/474
<br>Update README.md by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/475
<br>F-16CM migration to module by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/468
<br>Migrate Mirage F1 to new module type by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/473
<br>log_array added to logger by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/469
<br>F-15 - fix for #476 by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/477
<br>Note lfs as global by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/478
<br>Remove LoGetModelTime from BIOSStateMachine constructor by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/479
<br>F-15E ARC-210 added, this is a FM AM VHF UHF radio unit by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/480
<br>Convert JSON source files to lua by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/481
<br>Move JSON.lua to main source code by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/482
<br>Enable stylua for BIOS.lua and BIOSConfig.lua by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/446
<br>Indent log_table max depth reached message by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/483
<br>fixes issue #486 by @peterb154 in https://github.com/DCS-Skunkworks/dcs-bios/pull/487
<br>Beta Patch updates by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/492
<br>Changes from Stable Update by @WarLord211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/494
<br>Update outdated json files by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/496
<br>Fix Apache not generating JSON files by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/497
<br>LoGetAngularVelocity added to commondata by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/501
<br>vs code remarks fix, check dev0 for nil by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/500
<br>Fix A-10C II CMSP switches not working by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/498
<br>commondata updated json files by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/502
<br>ns430 remove glow control by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/499
<br>NS430 updated JSON by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/504
<br>update readme for average user by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/505
<br>M2000C Clock Ring Added Only Decrease by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/507
<br>DCS API metafile updated and by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/509
<br>Fix Addresses.h not generating by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/510
<br>Fix #506 AH-64D EUFD preset mode borked by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/511
<br>Mi-24P OP_DISTR_CONTROL removed by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/508
<br>Renamed argument to value for PerformClickableAction for clarification by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/512
<br>Fix AH-64D wiper switch out of range by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/513
<br>Fix #484 Gazelle VCB_POWER and missile cover by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/514
<br>T-45 Rear Bypass Hook added by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/515
<br>AJS-37 FR22 fix for device number by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/517
<br>Update issue templates by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/518
<br>Update issue templates by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/519
<br>#520 Standby Magnetic Compass by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/521
<br>Reverting standby compass pitch and bank by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/522
<br>F-15E lua local module renamed by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/526
<br>Delete DcsBiosCOMHandler.zip by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/531
<br>AV8BNA ICS_AUX_VOL  ICS_GND_VOL swap by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/533
<br>F-16C defog lever set to not cycle by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/535
<br>Mirage F1 Controls updated by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/534
<br>Node.js 16 actions are deprecated. by @emcek in https://github.com/DCS-Skunkworks/dcs-bios/pull/537
<br>Remove `physical variant` and `momentary_positions` by @emcek in https://github.com/DCS-Skunkworks/dcs-bios/pull/536
<br>Remove archived modules and code by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/538
<br>Update developerguide.adoc by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/539
<br>Developer guide links prettier by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/541
<br>Userdoc updated by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/540
<br>Delete DCS-BIOS-FLIGHTPANELS_Install Guide.pdf by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/542
<br>Start.html, fix spelling, wording, links by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/543
<br>Remove planes.html by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/545
<br>Generate developeruserguide.html by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/547
<br>Readme.md, fix spelling, wording, remove doc links to repo by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/544
<br>userguide.adoc, remove old info, fix links by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/546
<br>Update nightly release zip naming by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/548
<br>Update stylua to v0.20.0 by @charliefoxtwo in https://github.com/DCS-Skunkworks/dcs-bios/pull/549
<br>AH-64D::PLT_SAI_PITCH_TRIM change command by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/550
<br>Update L-39.lua by @RB211 in https://github.com/DCS-Skunkworks/dcs-bios/pull/554
<br>Change description FRONT/BACK to Front/Back by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/555
<br>#556 Harrier ODU Change case in text lines TEXT to Text by @jdahlblom in https://github.com/DCS-Skunkworks/dcs-bios/pull/557

## New Contributors
<br>@maciekish made their first contribution in https://github.com/DCS-Skunkworks/dcs-bios/pull/177
<br>@emcek made their first contribution in https://github.com/DCS-Skunkworks/dcs-bios/pull/181
<br>@peterb154 made their first contribution in https://github.com/DCS-Skunkworks/dcs-bios/pull/487
<br>@RB211 made their first contribution in https://github.com/DCS-Skunkworks/dcs-bios/pull/554

**Full Changelog**: https://github.com/DCS-Skunkworks/dcs-bios/compare/v0.7.49...v0.8
</details>

<details>
<summary><b>DCS Stable Update 2.8.7</b></summary>


DCS Offical Changelog : [2.8.7.42718](https://www.digitalcombatsimulator.com/en/news/changelog/stable/2.8.7.42718/) <br>

+Add MB-339 - Finished <br>
+Add F-15E <br>

<b>Changelog Modules:</b> <br>
#A-10C - Improvement for ARC-210 incl. Frequency Export <br>
#AH-64D - Fix Chaff/Flare Count issue  <br>
#AJS37 - Fix for #170; add missing gauges <br>
#C-101 - add New Lamps <br>
#F-16 - typo fix at EMERG_STRORE_JETT -> EMERG_STORE_JETT <br>
#Gazelle - fix for UHF Buttons <br>
#M-2000C - fix for #176; Add Total Fuel and Jauge Export as String <br>
#Mig-21 - Poti Fix <br>
#MirageF1 - add missing AN/ALE-40; add missing EE variant <br>
#P-47 - fix for #174 <br>
#Yak-52 - fix for Gyro <br>

<b>Changelog DCS-BIOS:</b> <br>
#Update README.adoc    <br>
#Update jquery to 3.7.0 <br>
#Add links to arduino examples and Bort <br>
#Userguide Fixes for #165 <br>
#cleanup - whitespaces <br>
#Add round function to DCS-BIOS Util <br>
</details>