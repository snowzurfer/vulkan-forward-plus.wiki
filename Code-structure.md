The barriers before and after the compute stage are found in ```fplus_renderer.cpp:1565``:

```cpp
void FPlusRenderer::SetupComputeCommandBuffers(const VulkanDevice &device) {
  // Cache common settings to all command buffers 
  VkCommandBufferBeginInfo cmd_buff_begin_info =
    tools::inits::CommandBufferBeginInfo(
        VK_COMMAND_BUFFER_USAGE_SIMULTANEOUS_USE_BIT);
  cmd_buff_begin_info.pInheritanceInfo = nullptr;

  VK_CHECK_RESULT(vkBeginCommandBuffer(
      cmd_buff_compute_, &cmd_buff_begin_info));

  // Use a barrier to allow the buffers to be read by the compute pipeline
  eastl::array<VkBufferMemoryBarrier, 1U> barriers_before;
  barriers_before[0U] = tools::inits::BufferMemoryBarrier(
    VK_ACCESS_SHADER_READ_BIT,
    VK_ACCESS_SHADER_WRITE_BIT,
    device.graphics_queue().index,
    device.compute_queue().index,
    light_idxs_buff_.buffer(),
    0U,
    light_idxs_buff_.size());

  vkCmdPipelineBarrier(
    cmd_buff_compute_,
    VK_PIPELINE_STAGE_FRAGMENT_SHADER_BIT,
    VK_PIPELINE_STAGE_COMPUTE_SHADER_BIT,
    0U,
    0, nullptr,
    barriers_before.size(),
    barriers_before.data(),
    0, nullptr);

  lights_cull_material_->BindPipeline(cmd_buff_compute_, VK_PIPELINE_BIND_POINT_COMPUTE);
  
  vkCmdBindDescriptorSets(
      cmd_buff_compute_,
      VK_PIPELINE_BIND_POINT_COMPUTE,
      pipe_layouts_[PipeLayoutTypes::GENERIC],
      0U,
      DescSetLayoutTypes::MODELS,
      desc_sets_.data(),
      0U,
      nullptr);

  vkCmdDispatch(cmd_buff_compute_, kWidthInTiles, kHeightInTiles, 1U);

  // Use a barrier to allow the buffers to be read by the compute pipeline
  eastl::array<VkBufferMemoryBarrier, 1U> barriers_after;
  barriers_after[0U] = tools::inits::BufferMemoryBarrier(
    VK_ACCESS_SHADER_WRITE_BIT,
    VK_ACCESS_SHADER_READ_BIT,
    device.compute_queue().index,
    device.graphics_queue().index,
    light_idxs_buff_.buffer(),
    0U,
    light_idxs_buff_.size());

  vkCmdPipelineBarrier(
    cmd_buff_compute_,
    VK_PIPELINE_STAGE_COMPUTE_SHADER_BIT,
    VK_PIPELINE_STAGE_FRAGMENT_SHADER_BIT,
    0U,
    0, nullptr,
    barriers_after.size(),
    barriers_after.data(),
    0, nullptr);


  VK_CHECK_RESULT(vkEndCommandBuffer(cmd_buff_compute_));
}
```

The shader which triggers the problem is ```fpshade.frag```, found in ```assets/shaders/```. The latest commit contains the shader as it triggers the exception. To stop it from triggering the exception, simply replace the line
```cpp
  uint li = 0;
  for (uint i = 0; i < 50; ++i) {
    if (i >= lights_count) {
      break;
    }
    li = lights_idxs[idx];
    lighting = lighting + CalcLighting(
        li,
        normal,
        pos_vs,
        diff_albedo,
        spec_albedo,
        spec_power);
    ++idx;
  }
```
with
```cpp
  uint li = 0;
  for (uint i = 0; i < 50; ++i) {
    li = lights_idxs[idx];
    lighting = lighting + CalcLighting(
        0,
        normal,
        pos_vs,
        diff_albedo,
        spec_albedo,
        spec_power);
    ++idx;
  }
```

The shaders are compiled at runtime using Google's shaderc library.
The main source file of the project are ```fplus/fplus_renderer.cpp```, and the rest of the files which implement the forward + are in ```fplus/```. The ```base``` folder contains the framework.