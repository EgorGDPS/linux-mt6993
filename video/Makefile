# videobuf2-dma-sg and v4l2-mem2mem are the kernel's own. If your configuration does not build them, copy
# drivers/media/common/videobuf2/videobuf2-dma-sg.c and drivers/media/v4l2-core/v4l2-mem2mem.c here: they are then built too.
obj-m := mt6993-dvfsrc.o mt6993-vcp.o mt6993-vcodec.o
mt6993-vcodec-y := vcodec-core.o vcodec-enc.o vcodec-dec.o
obj-m += $(patsubst $(src)/%.c,%.o,$(wildcard $(src)/videobuf2-dma-sg.c $(src)/v4l2-mem2mem.c))
