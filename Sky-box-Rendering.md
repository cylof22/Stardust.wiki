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
  1. 将Skybox对应的六张png图片读入到内存中，通过vkCmdCopyBufferToImage 将6张图片合并为一个2D Image的Array;
  2. 借助于s_copy_pass和s_copy_pipeline将2DImageArray转化为CubeImage. 主要的算法体现在VS_Quad_UL_INV.vert和
     FS_Copy_Images.frag之中。VK_QUAD_UL_INV.vert主要用来生成定点和纹理坐标；FS_Copy_Images.frag则负责对2DImageArray进行采样处
     理，并将sampler计算的结果发送到6个输出的Texture之中，构成了CubeImage的具体的数据。
* static void Cmd_Render_Skybox(VkCommandBuffer cmdbuf);
  通过ComputePipeline来生成Skybox所需要的几何数据，通过Triangle_strip来生成Skybox的最终渲染效果。