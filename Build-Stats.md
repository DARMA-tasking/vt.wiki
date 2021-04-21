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
<details> <summary> <b> CLICK HERE TO SEE PAST BUILDS </b> </summary><table style="width:100%"><tr><th>Run</th><th>Date</th><th>Total time</th><th>vt-lib time</th><th>Tests and Examples</th><th>Commit SHA</th></tr><tr><td><b>9</b></td><td>21 April 2021</td><td>39min 22sec</td><td>9min 25sec</td><td>29min 57sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/f3ac1b455fd8585c82c9bce7c8ab46f2ec6813c1'>Commit</a></td></tr><tr><td><b>8</b></td><td>20 April 2021</td><td>44min 24sec</td><td>10min 26sec</td><td>33min 58sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/33ff6600805a79544799bec23f586f357a240a4d'>Commit</a></td></tr><tr><td><b>7</b></td><td>20 April 2021</td><td>51min 14sec</td><td>9min 59sec</td><td>41min 15sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/89d3cddb7f603b66d76fd1f689690e0a9d6ea5b2'>Commit</a></td></tr><tr><td><b>6</b></td><td>20 April 2021</td><td>54min 49sec</td><td>10min 45sec</td><td>44min 4sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/4fdb57cf1ba642b459b4afb707e45e4cb4bf8817'>Commit</a></td></tr><tr><td><b>5</b></td><td>19 April 2021</td><td>49min 23sec</td><td>9min 27sec</td><td>39min 56sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/3006579a7fc27275c65eca4fae033b4b9743c4a7'>Commit</a></td></tr><tr><td><b>4</b></td><td>17 April 2021</td><td>45min 33sec</td><td>8min 46sec</td><td>36min 47sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/69009bde4fab75dfc200965267f31c95524a11ca'>Commit</a></td></tr><tr><td><b>3</b></td><td>17 April 2021</td><td>53min 32sec</td><td>10min 20sec</td><td>43min 12sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/a9ab0f8d6923d2e7a90653913b3f42680c7b73e7'>Commit</a></td></tr></table></details>
 
*** 
# Build Stats
Following graphs were generated using data created by [ClangBuildAnalyzer](https://github.com/aras-p/ClangBuildAnalyzer) 
## Templates that took longest to instantiate 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | ` checkpoint::instantiateObjSerializer<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>` | **360** | **320** |
| **1** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **320** |
| **2** | ` fmt::v7::detail::vformat_to<char>` | **395** | **280** |
| **3** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **237** |
| **4** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **189** |
| **5** | ` fmt::v7::detail::format_handler<fmt::v7::detail::buffer_appender<char>, char, fmt::v7::basic_format_context<fmt::v7::detail::buffer_appender<char>, char> >::on_format_specs` | **395** | **165** |
| **6** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **154** |
| **7** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **105** |
| **8** | ` fmt::v7::detail::write<char, std::back_insert_iterator<std::__cxx11::basic_string<char> >, long double, 0>` | **790** | **42** |
| **9** | ` checkpoint::dispatch::vrt::instantiateObjSerializerImpl<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>` | **360** | **82** |
| **10** | ` checkpoint::dispatch::vrt::InstantiateIfPossible<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, void>::registerIt` | **360** | **77** |
| **11** | ` checkpoint::dispatch::vrt::serializer_registry::makeObjIdx<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>` | **360** | **77** |
| **12** | ` checkpoint::dispatch::vrt::serializer_registry::Registrar<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>::Registrar` | **360** | **76** |
| **13** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **69** |
| **14** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::MsgSharedPtr` | **208** | **113** |
| **15** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::init` | **203** | **116** |
| **16** | ` vt::messageRef<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >` | **203** | **116** |
| **17** | ` vt::envelopeRef<vt::messaging::ActiveEnvelope>` | **203** | **114** |
| **18** | ` vt::debug::assert::assertOutInfo<short, const char *, const char *, const char *>` | **203** | **113** |
| **19** | ` vt::location::EntityLocationCoord<int>::EntityLocationCoord` | **160** | **129** |
| **20** | ` checkpoint::operator\|<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase>` | **360** | **55** |
| **21** | ` checkpoint::dispatch::Traverse::with<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>` | **360** | **55** |
| **22** | ` checkpoint::dispatch::SerializerDispatchByte<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase, checkpoint::dispatch::BasicDispatcher<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase> >::operator()<vt::runtime::component::detail::DiagnosticBase>` | **360** | **52** |
| **23** | ` checkpoint::dispatch::SerializerDispatchNonByte<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase, checkpoint::dispatch::BasicDispatcher<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase> >::operator()<vt::runtime::component::detail::DiagnosticBase>` | **360** | **51** |
| **24** | ` fmt::v7::detail::stringifier::operator()<long double>` | **395** | **46** |
*** 
## Template sets that took longest to instantiate 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates_sets.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates_sets.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | ` checkpoint::dispatch::Traverse::with<$>` | **3800** | **36** |
| **1** | ` checkpoint::dispatch::SerializerDispatchNonByte<$>::apply<$>` | **3786** | **34** |
| **2** | ` checkpoint::dispatch::SerializerDispatchNonByte<$>::applyStatic<$>` | **3297** | **38** |
| **3** | ` checkpoint::instantiateObjSerializer<$>` | **445** | **282** |
| **4** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<$>::_recur_register` | **445** | **282** |
| **5** | ` checkpoint::dispatch::BasicDispatcher<$>::serializeIntrusive` | **3219** | **38** |
| **6** | ` checkpoint::dispatch::vrt::instantiateObjSerializerImpl<$>` | **3115** | **40** |
| **7** | ` fmt::v7::detail::vformat_to<$>` | **395** | **280** |
| **8** | ` checkpoint::dispatch::vrt::InstantiateIfPossible<$>::registerIt` | **3115** | **33** |
| **9** | ` checkpoint::dispatch::vrt::serializer_registry::makeObjIdx<$>` | **3115** | **33** |
| **10** | ` checkpoint::dispatch::vrt::serializer_registry::Registrar<$>::Registrar` | **3115** | **32** |
| **11** | ` testing::internal::TypeParameterizedTestSuite<$>::Register` | **21** | **4570** |
| **12** | ` testing::internal::TypeParameterizedTest<$>::Register` | **38** | **2524** |
| **13** | ` testing::internal::TestFactoryImpl<$>::CreateTest` | **156** | **611** |
| **14** | ` vt::vrt::collection::CollectionManager::construct<$>` | **46** | **1972** |
| **15** | ` vt::vrt::collection::CollectionManager::constructMap<$>` | **46** | **1955** |
| **16** | ` vt::vrt::collection::CollectionBase<$>::migrate` | **66** | **1330** |
| **17** | ` vt::vrt::collection::CollectionElmAttorney<$>::migrate` | **66** | **1326** |
| **18** | ` vt::vrt::collection::CollectionManager::migrate<$>` | **66** | **1326** |
| **19** | ` vt::vrt::collection::CollectionManager::migrateOut<$>` | **66** | **1322** |
| **20** | ` std::make_unique<$>` | **2879** | **29** |
| **21** | ` vt::messaging::ActiveMessenger::sendMsg<$>` | **1273** | **65** |
| **22** | ` vt::messaging::ActiveMessenger::sendMsgImpl<$>` | **862** | **96** |
| **23** | ` vt::vrt::collection::CollectionManager::distConstruct<$>` | **46** | **1633** |
| **24** | ` vt::messaging::ActiveMessenger::sendMsgSerializableImpl<$>` | **117** | **641** |
*** 
## Most expensive headers 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_headers.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_headers.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | `src/vt/config.h` | **394** | **669** |
| **1** | `src/vt/messaging/message.h` | **340** | **763** |
| **2** | `src/vt/pool/pool.h` | **341** | **646** |
| **3** | `tests/extern/googletest/googletest/include/gtest/gtest.h` | **207** | **1007** |
| **4** | `tests/unit/test_harness.h` | **202** | **953** |
| **5** | `src/vt/runtime/component/component_pack.h` | **358** | **528** |
| **6** | `lib/fmt/fmt/format.h` | **790** | **237** |
| **7** | `tests/unit/data_message.h` | **202** | **924** |
| **8** | `src/vt/runtime/component/component.h` | **359** | **476** |
| **9** | `tests/unit/test_parallel_harness.h` | **96** | **1516** |
| **10** | `src/vt/messaging/active.h` | **205** | **706** |
| **11** | `src/vt/transport.h` | **29** | **4975** |
| **12** | `src/vt/runtime/component/diagnostic.h` | **362** | **377** |
| **13** | `src/vt/vrt/collection/manager.h` | **85** | **1249** |
| **14** | `checkpoint/install/include/checkpoint/checkpoint.h` | **362** | **285** |
| **15** | `src/vt/scheduler/scheduler.h` | **202** | **356** |
| **16** | `src/vt/pipe/callback/cb_union/cb_raw_base.h` | **137** | **410** |
| **17** | `src/vt/pipe/callback/handler_send/callback_send_tl.h` | **138** | **390** |
| **18** | `src/vt/context/context.h` | **356** | **150** |
| **19** | `src/vt/collective/reduce/operators/default_msg.h` | **125** | **413** |
*** 
