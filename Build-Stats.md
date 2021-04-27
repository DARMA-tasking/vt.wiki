- [Build History](https://github.com/DARMA-tasking/vt/wiki/Build-Stats#build-history)
- [Past Builds](https://github.com/DARMA-tasking/vt/wiki/Build-Stats#past-builds)
- [Templates that took longest to instantiate](https://github.com/DARMA-tasking/vt/wiki/Build-Stats#templates-that-took-longest-to-instantiate)
- [Template sets that took longest to instantiate](https://github.com/DARMA-tasking/vt/wiki/Build-Stats#template-sets-that-took-longest-to-instantiate)
- [Most expensive headers](https://github.com/DARMA-tasking/vt/wiki/Build-Stats#Most-expensive-headers)
- [ClangBuildAnalyzer full report](build_stats/build_result.txt)
***
# Build History
**NOTE. The following builds were run on GitHub Action runners that use [2-core CPU and 7 GB RAM](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources)** <br><br> 
Configuration:
- Compiler: **Clang-10**
- Linux: **Ubuntu 20.04**
- Build Type: **Release**
- Unity Build: **OFF**
- Production Mode: **OFF**
<br><br>[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/graph.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/graph.png)
## Past Builds
<details> <summary> <b> CLICK HERE TO SEE PAST BUILDS </b> </summary><table style="width:100%"><tr><th>Run</th><th>Date</th><th>Total time</th><th>vt-lib time</th><th>Tests and Examples</th><th>Commit SHA</th></tr><tr><td><b>13</b></td><td>27 April 2021</td><td>32min 6sec</td><td>6min 23sec</td><td>25min 43sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/eaa469580aad72ad119ff0b8ea93e096b14678c6'>Commit</a></td></tr><tr><td><b>12</b></td><td>26 April 2021</td><td>36min 29sec</td><td>7min 19sec</td><td>29min 10sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/02ff9f14fb898c5a989be0286386ad2159132873'>Commit</a></td></tr><tr><td><b>11</b></td><td>23 April 2021</td><td>28min 21sec</td><td>5min 39sec</td><td>22min 42sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/b46de03d09aa6172a56777859b20ab1357adfbb2'>Commit</a></td></tr><tr><td><b>10</b></td><td>23 April 2021</td><td>41min 41sec</td><td>9min 37sec</td><td>32min 4sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/93398cd160ed394e5e49c4eb8f18501e1abbc849'>Commit</a></td></tr><tr><td><b>9</b></td><td>21 April 2021</td><td>39min 22sec</td><td>9min 25sec</td><td>29min 57sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/f3ac1b455fd8585c82c9bce7c8ab46f2ec6813c1'>Commit</a></td></tr><tr><td><b>8</b></td><td>20 April 2021</td><td>44min 24sec</td><td>10min 26sec</td><td>33min 58sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/33ff6600805a79544799bec23f586f357a240a4d'>Commit</a></td></tr><tr><td><b>7</b></td><td>20 April 2021</td><td>51min 14sec</td><td>9min 59sec</td><td>41min 15sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/89d3cddb7f603b66d76fd1f689690e0a9d6ea5b2'>Commit</a></td></tr><tr><td><b>6</b></td><td>20 April 2021</td><td>54min 49sec</td><td>10min 45sec</td><td>44min 4sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/4fdb57cf1ba642b459b4afb707e45e4cb4bf8817'>Commit</a></td></tr><tr><td><b>5</b></td><td>19 April 2021</td><td>49min 23sec</td><td>9min 27sec</td><td>39min 56sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/3006579a7fc27275c65eca4fae033b4b9743c4a7'>Commit</a></td></tr><tr><td><b>4</b></td><td>17 April 2021</td><td>45min 33sec</td><td>8min 46sec</td><td>36min 47sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/69009bde4fab75dfc200965267f31c95524a11ca'>Commit</a></td></tr><tr><td><b>3</b></td><td>17 April 2021</td><td>53min 32sec</td><td>10min 20sec</td><td>43min 12sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/a9ab0f8d6923d2e7a90653913b3f42680c7b73e7'>Commit</a></td></tr></table></details>
 
*** 
# Build Stats
Following graphs were generated using data created by [ClangBuildAnalyzer](https://github.com/aras-p/ClangBuildAnalyzer) 
## Templates that took longest to instantiate 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | ` checkpoint::instantiateObjSerializer<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>` | **360** | **289** |
| **1** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **289** |
| **2** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **217** |
| **3** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **170** |
| **4** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **138** |
| **5** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **93** |
| **6** | ` checkpoint::dispatch::vrt::instantiateObjSerializerImpl<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>` | **360** | **72** |
| **7** | ` checkpoint::dispatch::vrt::InstantiateIfPossible<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, void>::registerIt` | **360** | **68** |
| **8** | ` checkpoint::dispatch::vrt::serializer_registry::makeObjIdx<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>` | **360** | **67** |
| **9** | ` checkpoint::dispatch::vrt::serializer_registry::Registrar<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>::Registrar` | **360** | **67** |
| **10** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::init` | **203** | **111** |
| **11** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::MsgSharedPtr` | **205** | **110** |
| **12** | ` vt::messageRef<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >` | **203** | **111** |
| **13** | ` vt::envelopeRef<vt::messaging::ActiveEnvelope>` | **203** | **109** |
| **14** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **61** |
| **15** | ` vt::debug::assert::assertOutInfo<short, const char *, const char *, const char *>` | **203** | **108** |
| **16** | ` vt::location::EntityLocationCoord<int>::EntityLocationCoord` | **160** | **121** |
| **17** | ` checkpoint::operator\|<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase>` | **360** | **49** |
| **18** | ` checkpoint::dispatch::Traverse::with<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>` | **360** | **49** |
| **19** | ` checkpoint::dispatch::SerializerDispatchByte<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase, checkpoint::dispatch::BasicDispatcher<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase> >::operator()<vt::runtime::component::detail::DiagnosticBase>` | **360** | **46** |
| **20** | ` checkpoint::dispatch::vrt::instantiateObjSerializerImpl<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer> >` | **360** | **46** |
| **21** | ` checkpoint::dispatch::SerializerDispatchNonByte<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase, checkpoint::dispatch::BasicDispatcher<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase> >::operator()<vt::runtime::component::detail::DiagnosticBase>` | **360** | **46** |
| **22** | ` checkpoint::dispatch::SerializerDispatchNonByte<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase, checkpoint::dispatch::BasicDispatcher<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase> >::apply<vt::runtime::component::detail::DiagnosticBase>` | **360** | **45** |
| **23** | ` testing::internal::TypeParameterizedTestSuite<TestConstruct, testing::internal::Templates1<test_construct_1>, testing::internal::Types8<vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<int>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<long>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<std::__cxx11::basic_string<char> >, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<test_data::A>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<test_data::B>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<test_data::C>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<int, int>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<long, long> > >::Register` | **1** | **16130** |
| **24** | ` testing::internal::TypeParameterizedTest<TestConstruct, testing::internal::TemplateSel<test_construct_1>, testing::internal::Types8<vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<int>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<long>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<std::__cxx11::basic_string<char> >, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<test_data::A>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<test_data::B>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<test_data::C>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<int, int>, vt::tests::unit::no_idx::multi_param_no_idx_::TestCol<long, long> > >::Register` | **1** | **16129** |
*** 
## Template sets that took longest to instantiate 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates_sets.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates_sets.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | ` checkpoint::dispatch::Traverse::with<$>` | **3799** | **33** |
| **1** | ` checkpoint::dispatch::SerializerDispatchNonByte<$>::apply<$>` | **3786** | **31** |
| **2** | ` checkpoint::dispatch::SerializerDispatchNonByte<$>::applyStatic<$>` | **3266** | **34** |
| **3** | ` checkpoint::instantiateObjSerializer<$>` | **445** | **254** |
| **4** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<$>::_recur_register` | **445** | **254** |
| **5** | ` checkpoint::dispatch::vrt::instantiateObjSerializerImpl<$>` | **3115** | **36** |
| **6** | ` checkpoint::dispatch::BasicDispatcher<$>::serializeIntrusive` | **3210** | **34** |
| **7** | ` checkpoint::dispatch::vrt::InstantiateIfPossible<$>::registerIt` | **3115** | **30** |
| **8** | ` checkpoint::dispatch::vrt::serializer_registry::makeObjIdx<$>` | **3115** | **29** |
| **9** | ` checkpoint::dispatch::vrt::serializer_registry::Registrar<$>::Registrar` | **3115** | **29** |
| **10** | ` testing::internal::TypeParameterizedTestSuite<$>::Register` | **21** | **4090** |
| **11** | ` testing::internal::TypeParameterizedTest<$>::Register` | **38** | **2260** |
| **12** | ` testing::internal::TestFactoryImpl<$>::CreateTest` | **156** | **548** |
| **13** | ` vt::vrt::collection::CollectionManager::construct<$>` | **46** | **1833** |
| **14** | ` vt::vrt::collection::CollectionManager::constructMap<$>` | **46** | **1819** |
| **15** | ` vt::vrt::collection::CollectionBase<$>::migrate` | **66** | **1255** |
| **16** | ` vt::vrt::collection::CollectionElmAttorney<$>::migrate` | **66** | **1253** |
| **17** | ` vt::vrt::collection::CollectionManager::migrate<$>` | **66** | **1253** |
| **18** | ` vt::vrt::collection::CollectionManager::migrateOut<$>` | **66** | **1248** |
| **19** | ` std::make_unique<$>` | **2714** | **30** |
| **20** | ` vt::messaging::ActiveMessenger::sendMsg<$>` | **1269** | **59** |
| **21** | ` vt::messaging::ActiveMessenger::sendMsgImpl<$>` | **862** | **87** |
| **22** | ` vt::vrt::collection::CollectionManager::distConstruct<$>` | **46** | **1533** |
| **23** | ` vt::messaging::ActiveMessenger::sendMsgSerializableImpl<$>` | **117** | **574** |
| **24** | ` vt::runtime::component::detail::DiagnosticBase::serialize<$>` | **2520** | **24** |
*** 
## Most expensive headers 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_headers.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_headers.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | `src/vt/pool/pool.h` | **341** | **646** |
| **1** | `src/vt/messaging/message.h` | **340** | **637** |
| **2** | `src/vt/runtime/component/component_pack.h` | **358** | **550** |
| **3** | `tests/extern/googletest/googletest/include/gtest/gtest.h` | **208** | **925** |
| **4** | `src/vt/runtime/component/component.h` | **359** | **502** |
| **5** | `tests/unit/test_harness.h` | **202** | **752** |
| **6** | `src/vt/runtime/component/diagnostic.h` | **360** | **417** |
| **7** | `src/vt/messaging/active.h` | **207** | **712** |
| **8** | `tests/unit/data_message.h` | **202** | **718** |
| **9** | `src/vt/config.h` | **394** | **352** |
| **10** | `src/vt/transport.h` | **29** | **4554** |
| **11** | `tests/unit/test_parallel_harness.h` | **96** | **1342** |
| **12** | `src/vt/vrt/collection/manager.h` | **82** | **1210** |
| **13** | `checkpoint/install/include/checkpoint/checkpoint.h` | **361** | **261** |
| **14** | `src/vt/scheduler/scheduler.h` | **202** | **359** |
| **15** | `lib/fmt/include/fmt/core.h` | **396** | **168** |
| **16** | `src/vt/pipe/callback/cb_union/cb_raw_base.h` | **137** | **420** |
| **17** | `src/vt/pipe/callback/handler_send/callback_send_tl.h` | **138** | **401** |
| **18** | `src/vt/collective/reduce/operators/default_msg.h` | **125** | **421** |
| **19** | `src/vt/context/context.h` | **356** | **144** |
*** 
