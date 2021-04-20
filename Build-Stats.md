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
<details> <summary> <b> CLICK HERE TO SEE PAST BUILDS </b> </summary><table style="width:100%"><tr><th>Run</th><th>Date</th><th>Total time</th><th>vt-lib time</th><th>Tests and Examples</th><th>Commit SHA</th></tr><tr><td><b>6</b></td><td>20 April 2021</td><td>54min 49sec</td><td>10min 45sec</td><td>44min 4sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/4fdb57cf1ba642b459b4afb707e45e4cb4bf8817'>Commit</a></td></tr><tr><td><b>5</b></td><td>19 April 2021</td><td>49min 23sec</td><td>9min 27sec</td><td>39min 56sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/3006579a7fc27275c65eca4fae033b4b9743c4a7'>Commit</a></td></tr><tr><td><b>4</b></td><td>17 April 2021</td><td>45min 33sec</td><td>8min 46sec</td><td>36min 47sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/69009bde4fab75dfc200965267f31c95524a11ca'>Commit</a></td></tr><tr><td><b>3</b></td><td>17 April 2021</td><td>53min 32sec</td><td>10min 20sec</td><td>43min 12sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/a9ab0f8d6923d2e7a90653913b3f42680c7b73e7'>Commit</a></td></tr></table></details>
 
*** 
# Build Stats
Following graphs were generated using data created by [ClangBuildAnalyzer](https://github.com/aras-p/ClangBuildAnalyzer) 
## Templates that took longest to instantiate 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | ` checkpoint::instantiateObjSerializer<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>` | **360** | **371** |
| **1** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **371** |
| **2** | ` fmt::v7::detail::vformat_to<char>` | **395** | **321** |
| **3** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **269** |
| **4** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **215** |
| **5** | ` fmt::v7::detail::format_handler<fmt::v7::detail::buffer_appender<char>, char, fmt::v7::basic_format_context<fmt::v7::detail::buffer_appender<char>, char> >::on_format_specs` | **395** | **185** |
| **6** | ` vt::location::EntityLocationCoord<int>::EntityLocationCoord` | **492** | **147** |
| **7** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **173** |
| **8** | ` std::make_unique<vt::location::EntityLocationCoord<int>>` | **246** | **233** |
| **9** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **118** |
| **10** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::MsgSharedPtr` | **322** | **128** |
| **11** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::init` | **308** | **133** |
| **12** | ` vt::messageRef<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >` | **308** | **133** |
| **13** | ` vt::envelopeRef<vt::messaging::ActiveEnvelope>` | **308** | **131** |
| **14** | ` vt::debug::assert::assertOutInfo<short, const char *, const char *, const char *>` | **308** | **130** |
| **15** | ` fmt::v7::detail::write<char, std::back_insert_iterator<std::__cxx11::basic_string<char> >, long double, 0>` | **790** | **49** |
| **16** | ` vt::location::EntityLocationCoord<unsigned long>::EntityLocationCoord` | **492** | **76** |
| **17** | ` checkpoint::dispatch::vrt::instantiateObjSerializerImpl<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>` | **360** | **101** |
| **18** | ` checkpoint::dispatch::vrt::InstantiateIfPossible<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, void>::registerIt` | **360** | **95** |
| **19** | ` checkpoint::dispatch::vrt::serializer_registry::makeObjIdx<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>` | **360** | **94** |
| **20** | ` checkpoint::dispatch::vrt::serializer_registry::Registrar<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter>::Registrar` | **360** | **94** |
| **21** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **78** |
| **22** | ` checkpoint::instantiateObjSerializer<vt::vrt::collection::storage::StoreElmBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>` | **246** | **109** |
| **23** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::vrt::collection::storage::StoreElmBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **246** | **109** |
| **24** | ` checkpoint::operator\|<checkpoint::Footprinter, vt::runtime::component::detail::DiagnosticBase>` | **360** | **67** |
*** 
## Template sets that took longest to instantiate 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates_sets.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates_sets.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | ` checkpoint::dispatch::Traverse::with<$>` | **5020** | **32** |
| **1** | ` checkpoint::instantiateObjSerializer<$>` | **618** | **265** |
| **2** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<$>::_recur_register` | **618** | **265** |
| **3** | ` checkpoint::dispatch::vrt::instantiateObjSerializerImpl<$>` | **4326** | **37** |
| **4** | ` std::make_unique<$>` | **4383** | **35** |
| **5** | ` checkpoint::dispatch::SerializerDispatchNonByte<$>::apply<$>` | **4997** | **30** |
| **6** | ` checkpoint::dispatch::SerializerDispatchNonByte<$>::applyStatic<$>` | **3402** | **43** |
| **7** | ` checkpoint::dispatch::BasicDispatcher<$>::serializeIntrusive` | **3231** | **44** |
| **8** | ` checkpoint::dispatch::vrt::InstantiateIfPossible<$>::registerIt` | **4326** | **31** |
| **9** | ` checkpoint::dispatch::vrt::serializer_registry::makeObjIdx<$>` | **4326** | **30** |
| **10** | ` checkpoint::dispatch::vrt::serializer_registry::Registrar<$>::Registrar` | **4326** | **30** |
| **11** | ` fmt::v7::detail::vformat_to<$>` | **395** | **321** |
| **12** | ` testing::internal::TypeParameterizedTestSuite<$>::Register` | **21** | **5164** |
| **13** | ` testing::internal::TypeParameterizedTest<$>::Register` | **38** | **2853** |
| **14** | ` testing::internal::TestFactoryImpl<$>::CreateTest` | **160** | **674** |
| **15** | ` vt::messaging::ActiveMessenger::sendMsg<$>` | **1453** | **71** |
| **16** | ` vt::vrt::collection::CollectionManager::construct<$>` | **46** | **2246** |
| **17** | ` vt::vrt::collection::CollectionManager::constructMap<$>` | **46** | **2224** |
| **18** | ` vt::vrt::collection::CollectionBase<$>::migrate` | **66** | **1535** |
| **19** | ` vt::vrt::collection::CollectionElmAttorney<$>::migrate` | **66** | **1531** |
| **20** | ` vt::vrt::collection::CollectionManager::migrate<$>` | **66** | **1531** |
| **21** | ` vt::vrt::collection::CollectionManager::migrateOut<$>` | **66** | **1525** |
| **22** | ` vt::messaging::ActiveMessenger::sendMsgImpl<$>` | **1019** | **97** |
| **23** | ` vt::messaging::ActiveMessenger::sendMsgSerializableImpl<$>` | **117** | **740** |
| **24** | ` vt::vrt::collection::CollectionManager::distConstruct<$>` | **46** | **1859** |
*** 
## Most expensive headers 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_headers.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_headers.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | `src/vt/transport.h` | **231** | **5110** |
| **1** | `tests/unit/test_harness.h` | **202** | **4003** |
| **2** | `src/vt/vrt/collection/collection_headers.h` | **232** | **1640** |
| **3** | `src/vt/vrt/collection/manager.h` | **315** | **1155** |
| **4** | `tests/unit/test_parallel_harness.h` | **183** | **1806** |
| **5** | `src/vt/config.h` | **394** | **778** |
| **6** | `src/vt/pool/pool.h` | **341** | **783** |
| **7** | `src/vt/collective/collective_alg.h` | **276** | **947** |
| **8** | `src/vt/messaging/active.h` | **317** | **779** |
| **9** | `src/vt/runtime/component/component_pack.h` | **357** | **623** |
| **10** | `src/vt/pipe/callback/cb_union/cb_raw_base.h` | **281** | **780** |
| **11** | `src/vt/collective/reduce/operators/default_msg.h` | **276** | **787** |
| **12** | `lib/fmt/fmt/format.h` | **790** | **272** |
| **13** | `src/vt/pipe/callback/handler_send/callback_send_tl.h` | **282** | **751** |
| **14** | `tests/extern/googletest/googletest/include/gtest/gtest.h` | **213** | **919** |
| **15** | `src/vt/runtime/component/diagnostic.h` | **361** | **443** |
| **16** | `src/vt/sequence/sequencer_headers.h` | **237** | **651** |
| **17** | `checkpoint/install/include/checkpoint/checkpoint.h` | **361** | **338** |
| **18** | `src/vt/vrt/context/context_vrtmanager.h` | **238** | **473** |
| **19** | `src/vt/rdmahandle/manager.h` | **257** | **372** |
*** 
