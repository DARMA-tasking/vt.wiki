- [Build History](https://github.com/DARMA-tasking/vt/wiki/Build-Stats#build-history)
- [Past Builds](https://github.com/DARMA-tasking/vt/wiki/Build-Stats#past-builds)
- [Templates that took longest to instantiate](https://github.com/DARMA-tasking/vt/wiki/Build-Stats#templates-that-took-longest-to-instantiate)
***
# Build History
**NOTE. The following builds were run on GitHub Action runners that use [2-core CPU and 7 GB RAM](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources)**
 <br><br>[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/graph.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/graph.png)
## Past Builds
<details> <summary> <b> CLICK HERE TO SEE PAST BUILDS </b> </summary><table style="width:100%"><tr><th>Run</th><th>Date</th><th>Total time</th><th>vt-lib time</th><th>Tests and Examples</th><th>Commit SHA</th></tr><tr><td><b>4</b></td><td>17 April 2021</td><td>45min 33sec</td><td>8min 46sec</td><td>36min 47sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/69009bde4fab75dfc200965267f31c95524a11ca'>Commit</a></td></tr><tr><td><b>3</b></td><td>17 April 2021</td><td>53min 32sec</td><td>10min 20sec</td><td>43min 12sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/a9ab0f8d6923d2e7a90653913b3f42680c7b73e7'>Commit</a></td></tr><tr><td><b>2</b></td><td>16 April 2021</td><td>47min 31sec</td><td>9min 21sec</td><td>38min 10sec</td><td><a href='https://github.com/DARMA-tasking/vt/commit/971fa98f10b94df4057e589808063beb8e94c43e'>Commit</a></td></tr></table></details>
 
*** 
# Build stats
## Templates that took longest to instantiate 
[![](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates.png)](https://github.com/DARMA-tasking/vt/wiki/build_stats/most_expensive_templates.png)
| Label | Name | Times | Avg (ms) |
|:---:|:---:|---|---|
| **0** | ` checkpoint::instantiateObjSerializer<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>` | **360** | **282** |
| **1** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **282** |
| **2** | ` fmt::v7::detail::vformat_to<char>` | **395** | **252** |
| **3** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **202** |
| **4** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **159** |
| **5** | ` fmt::v7::detail::format_handler<fmt::v7::detail::buffer_appender<char>, char, fmt::v7::basic_format_context<fmt::v7::detail::buffer_appender<char>, char> >::on_format_specs` | **395** | **144** |
| **6** | ` vt::location::EntityLocationCoord<int>::EntityLocationCoord` | **492** | **110** |
| **7** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **129** |
| **8** | ` std::make_unique<vt::location::EntityLocationCoord<int>>` | **246** | **180** |
| **9** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **360** | **86** |
| **10** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::init` | **308** | **98** |
| **11** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::MsgSharedPtr` | **314** | **96** |
| **12** | ` vt::messageRef<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >` | **308** | **97** |
| **13** | ` fmt::v7::detail::write<char, std::back_insert_iterator<std::__cxx11::basic_string<char> >, long double, 0>` | **790** | **37** |
***