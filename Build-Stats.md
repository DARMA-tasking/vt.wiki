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
<details> <summary> <b> CLICK HERE TO SEE PAST BUILDS </b> </summary><table style="width:100%"><tr><th>Run</th><th>Date</th><th>Total time</th><th>vt-lib time</th><th>Tests and Examples</th><th>Commit SHA</th></tr><tr><td><b>6</b></td><td>19 April 2021</td><td>45min 20sec</td><td>8min 44sec</td><td>36min 36sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/4fdb57cf1ba642b459b4afb707e45e4cb4bf8817'>Commit</a></td></tr><tr><td><b>5</b></td><td>19 April 2021</td><td>49min 23sec</td><td>9min 27sec</td><td>39min 56sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/3006579a7fc27275c65eca4fae033b4b9743c4a7'>Commit</a></td></tr><tr><td><b>4</b></td><td>17 April 2021</td><td>45min 33sec</td><td>8min 46sec</td><td>36min 47sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/69009bde4fab75dfc200965267f31c95524a11ca'>Commit</a></td></tr><tr><td><b>3</b></td><td>17 April 2021</td><td>53min 32sec</td><td>10min 20sec</td><td>43min 12sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/a9ab0f8d6923d2e7a90653913b3f42680c7b73e7'>Commit</a></td></tr></table></details>
 
*** 
# Build Stats
Following graphs were generated using data created by [ClangBuildAnalyzer](https://github.com/aras-p/ClangBuildAnalyzer) 
## Templates that took longest to instantiate 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | ` checkpoint::instantiateObjSerializer<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>` | **360** | **283** |
| **1** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **283** |
| **2** | ` fmt::v7::detail::vformat_to<char>` | **395** | **244** |
| **3** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **202** |
| **4** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **159** |
| **5** | ` fmt::v7::detail::format_handler<fmt::v7::detail::buffer_appender<char>, char, fmt::v7::basic_format_context<fmt::v7::detail::buffer_appender<char>, char> >::on_format_specs` | **395** | **141** |
| **6** | ` vt::location::EntityLocationCoord<int>::EntityLocationCoord` | **492** | **111** |
| **7** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **128** |
| **8** | ` std::make_unique<vt::location::EntityLocationCoord<int>>` | **246** | **180** |
| **9** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **86** |
| **10** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::init` | **308** | **100** |
| **11** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::MsgSharedPtr` | **315** | **98** |
| **12** | ` vt::messageRef<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >` | **308** | **100** |
| **13** | ` vt::envelopeRef<vt::messaging::ActiveEnvelope>` | **308** | **98** |
*** 
## Template sets that took longest to instantiate 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates_sets.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates_sets.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | ` std::unordered_map<$>` | **22792** | **13** |
| **1** | ` std::_Hashtable<$>` | **23888** | **11** |
| **2** | ` std::unique_ptr<$>` | **16227** | **11** |
| **3** | ` std::__uniq_ptr_impl<$>` | **16227** | **10** |
| **4** | ` std::__detail::_Hashtable_alloc<$>` | **23888** | **6** |
| **5** | ` std::tuple<$>` | **29297** | **4** |
| **6** | ` std::pair<$>` | **29666** | **4** |
| **7** | ` checkpoint::instantiateObjSerializer<$>` | **618** | **202** |
| **8** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<$>::_recur_register` | **618** | **202** |
| **9** | ` checkpoint::dispatch::Traverse::with<$>` | **5009** | **24** |
| **10** | ` checkpoint::dispatch::vrt::instantiateObjSerializerImpl<$>` | **4326** | **28** |
| **11** | ` std::__detail::_Hash_node<$>` | **22801** | **5** |
| **12** | ` std::__detail::_Hash_node_value_base<$>` | **22800** | **5** |
| **13** | ` std::__and_<$>` | **76010** | **1** |
*** 
## Most expensive headers 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_headers.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_headers.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | `src/vt/transport.h` | **231** | **3959** |
| **1** | `tests/unit/test_harness.h` | **202** | **3093** |
| **2** | `src/vt/vrt/collection/collection_headers.h` | **232** | **1281** |
| **3** | `src/vt/vrt/collection/manager.h` | **299** | **950** |
| **4** | `tests/unit/test_parallel_harness.h` | **183** | **1408** |
| **5** | `src/vt/config.h` | **394** | **586** |
| **6** | `src/vt/pool/pool.h` | **341** | **589** |
| **7** | `src/vt/collective/collective_alg.h` | **275** | **731** |
| **8** | `src/vt/messaging/active.h` | **314** | **602** |
| **9** | `src/vt/pipe/callback/cb_union/cb_raw_base.h` | **283** | **599** |
| **10** | `src/vt/collective/reduce/operators/default_msg.h` | **276** | **608** |
| **11** | `src/vt/runtime/component/component_pack.h` | **358** | **466** |
| **12** | `src/vt/pipe/callback/handler_send/callback_send_tl.h` | **282** | **581** |
| **13** | `lib/fmt/fmt/format.h` | **790** | **207** |
| **14** | `tests/extern/googletest/googletest/include/gtest/gtest.h` | **212** | **716** |
| **15** | `src/vt/runtime/component/diagnostic.h` | **360** | **333** |
| **16** | `src/vt/sequence/sequencer_headers.h` | **237** | **506** |
| **17** | `checkpoint/install/include/checkpoint/checkpoint.h` | **361** | **251** |
| **18** | `src/vt/vrt/context/context_vrtmanager.h` | **239** | **367** |
| **19** | `src/vt/rdmahandle/manager.h` | **257** | **288** |
*** 
