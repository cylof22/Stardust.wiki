The main function used to rendering sky box is as follow:
* int Create_Skybox_Geometry(void);
  生成一组长度为14的Triangle Strip所需要的vkMemory和vkBuffer.
* int Create_Skybox_Pipeline(void); 
  利用Skybox对应的Vertex Shader和Fragment Shader来生成整个Skybox的渲染pipeline, 基于VK_PRIMITIVE_TRIANGLE_STRIP.
* static int Create_Skybox_Generate_Pipeline(void); 
  
  利用Vulkan的Compute Shader来生成Skybox需要的几何数据。主要的算法如下：
  layout(local_size_x = 14) in;
  int WA_local_size_x14;
  int WA_local_size_y1;
  int WA_local_size_z1;

  layout(binding = 6, std430) writeonly buffer SKYBOX
  {
     vec4 vertex[14];
  } g_skybox;

  void main(void)
  {
     // below code generates 14 tri strip cube geometry
     int b = 1 << int(gl_GlobalInvocationID.x);
     float x = (2.0 * float((0x287a & b) != 0) - 1.0) * 1000.0;
     float y = (2.0 * float((0x02af & b) != 0) - 1.0) * 1000.0;
     float z = (2.0 * float((0x31e3 & b) != 0) - 1.0) * 1000.0;
     g_skybox.vertex[gl_GlobalInvocationID.x] = vec4(x, y, z, 1.0);
  }
* int Create_Skybox_Image(void);
  分配Skybox所需要的6个vkImage以及其对应的vkImageView.
* int Render_To_Skybox_Image(void);
  函数比较复杂。目前看来主要是用来讲Skybox对应的图片加入的显存中。同时要将图片集中在一起，然后通过Staging Buffer的办法来实现Optimal Tiling. 6张PNG图片合并为一个Cube box.
* static void Cmd_Render_Skybox(VkCommandBuffer cmdbuf);
  通过ComputePipeline来生成Skybox所需要的几何数据，通过Triangle_strip来生成Skybox的最终渲染效果。