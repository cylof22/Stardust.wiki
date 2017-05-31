The following are the main functions used to rendering the particle. The main function includes, skybox rendering, fractal rendering, and particle rendering. The size of the particle depends on the core size of the platform.

//============================================================================= 
static int                            Demo_Init(void); 
static int                            Demo_Shutdown(void); 
static int                            Demo_Update(void); 
static void                           Update_Camera(void); 
static int                            Update_Constant_Memory(void); 
static int                            Create_Depth_Stencil(void); 
static int                            Create_Common_Dset(void); 
static void                           Update_Common_Dset(void); 
static int                            Create_Constant_Memory(void); 
static int                            Create_Particles(void); 
static int                            Create_Skybox_Geometry(void); 
static int                            Create_Float_Renderpass(void); 
static int                            Init_Dynamic_States(void); 
static int                            Create_Skybox_Pipeline(void); 
static int                            Create_Skybox_Generate_Pipeline(void); 
static int                            Create_Particle_Pipeline(void); 
static int                            Create_Display_Renderpass(void); 
static int                            Create_Display_Pipeline(void); 
static int                            Create_Copy_Renderpass(void); 
static int                            Create_Copy_Pipeline(void); 
static int                            Create_Window_Framebuffer(void); 
static int                            Create_Float_Image_And_Framebuffer(void); 
static int                            Create_Skybox_Image(void); 
static int                            Create_Palette_Images(void); 
static int                            Render_To_Skybox_Image(void); 
static int                            Render_To_Palette_Images(void); 
static int                            Init_Particle_Thread(THREAD_DATA *thrd); 
static int                            Finish_Particle_Thread(THREAD_DATA *thrd); 
static int                            Release_Particle_Thread(THREAD_DATA *thrd); 
static int                            Update_Particle_Thread(THREAD_DATA *thrd); 
static int                            SDLCALL Particle_Thread(void *data); 
static void                           Cmd_Clear(VkCommandBuffer cmdbuf); 
static void                           Cmd_Display_Fractal(VkCommandBuffer cmdbuf); 
static void                           Cmd_Render_Skybox(VkCommandBuffer cmdbuf); 
