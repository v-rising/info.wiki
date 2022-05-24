Type: GaussianBlurJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.GaussianBlurJob
	System.Void Unity.Jobs.IJob.Execute()
		System.Int32 2 = 2

		..ctor()

		..ctor()

		this.BoxesForGauss()
		System.Single local6 =  * 0.5

		this.BoxBlur()
		System.Single local8 = local6 * 0.5

		this.BoxBlur()
		System.Single local10 =  * 0.5

		this.BoxBlur()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.GaussianBlurJob
	System.Void BoxBlur(Unity.Collections.NativeArray`1<System.Byte> src, Unity.Collections.NativeArray`1<System.Byte> dst, System.Int32 r)
		. = 0

		this.BoxBlurHorizontal(src, dst, r) //(NativeArray`1 src, NativeArray`1 dst, Int32 r)

		this.BoxBlurTotal()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.GaussianBlurJob
	System.Void BoxBlurHorizontal(Unity.Collections.NativeArray`1<System.Byte> src, Unity.Collections.NativeArray`1<System.Byte> dst, System.Int32 r)
		ulong local4 = 0

		if (this.Height > local4)
		    System.Int32 width = this.Width
		    System.Int32 local6 = r + 1
		    ulong local7 = 0
		    ulong local8 = 0
		    System.Int32 local9 = width * local4
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local10 = 0
		    System.Int32 local11 = r - 1
		    local7 += local4
		    local10 += 2
		    local8 += local4

		    if (local10 < r)
		        local6 += local10
		    endif
            
		    System.Int32 0 = 0
		    local6 += 0
		    local9 += local6
		     += local6
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Int32 local12 = r + 1
		    local10 -= local9
		    local6 += local10
		    local9 += 1
		    local9.m_value = constant8

		    if (constant5 != 0)
                goto INSN_1832E30C0
            endif
		    local12 = local6
		    local10 -= constant10

		    if (local6 >= local10)
                goto INSN_1832E3198
            endif
		    local6 = local9
		    System.Int32 local14 = local9 + 1
		    local10 -= local10
		    local6 += local10
		    local9 += 1
		    local6 += 1
		    local12 += 1
		    local10.m_value = local10
		    local10 -= constant14

		    INSN_1832E3198:
		    local10 -= constant14

		    if (local10 >= local10)
                goto INSN_1832E3206
            endif
		    local9 -= local9
		    local9 += constant2
		    local4 -= local10
		    local6 = local9
		    local6 += local4
		    local9 += 1
		    local10 += 1

		    INSN_1832E3206:
		    local4 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.GaussianBlurJob
	System.Void BoxBlurTotal(Unity.Collections.NativeArray`1<System.Byte> src, Unity.Collections.NativeArray`1<System.Byte> dst, System.Int32 r)
		System.Int32 width = this.Width
		ulong local5 = 0

		if (width > 0)
		    System.Int32 height = this.Height
		    System.Int32 local7 = r + 1
		    ulong local9 = 0
		    ulong local10 = 0
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Int32 local11 = height - 1
		    System.Int32 local12 = width * r
		    System.Int32 local13 = local11 * width
		    System.Int32 local15 = local7 * src
		    local12 += local5
		    local13 += local5
		    local5 += width
		    local5 -= local5
		    local5 += 1
		    local5 += local5
		    local9 += constant5
		    src += local13
		    local10 += constant5

		    if (r == 2)

		        if (local5 >= r)
                    goto INSN_1832E33A2
                endif
		        System.Int32 local16 = width * local5
		        local16 += local5
		        local15 += local5

		        INSN_1832E33A2:
		        System.Int32 0 = 0
		        local15 += 0
		        ulong local17 = 0
		        local5 -= src
		        local15 += local5
		        System.Int32 width2 = this.Width
		        local12 += width2
		        local5 += width2
		        local5.m_value = local5

		        if (r != 0)
                    goto INSN_1832E33D0
                endif
		        width = width2
		        System.Int32 height2 = this.Height
		        height2 -= constant9

		        if (local7 >= height2)
                    goto INSN_1832E349D
                endif
		        local17 -= height2
		        local15 += local17
		        System.Int32 width3 = this.Width
		        local7 += 1
		        local5 += width3
		        local12 += width3
		        local5 += width3
		        local5.m_value = height2
		        System.Int32 height3 = this.Height
		        width = width3

		        INSN_1832E349D:
		        local12 = height3
		        local12 -= constant11

		        if (local12 >= height3)
                    goto INSN_1832E350A
                endif
		        local13 -= height3
		        local15 += local13
		        System.Int32 width4 = this.Width
		        local12 += 1
		        local5 += width4
		        local5 += width4
		        local5.m_value = height3
		        System.Int32 height4 = this.Height
		        width = width4

		        INSN_1832E350A:
		        local5 += 1
		        local8 += 1
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapMaker.GaussianBlurJob
	System.Void BoxesForGauss(System.Single sigma, Unity.Collections.NativeArray`1<System.Single> boxes)
		System.Int32 m_Length = boxes.m_Length
		System.Single local4 = sigma * 12
		ulong local7 = 0
		System.Single local11 = local7 * -4
		ulong local13 = 0
		 += 8
		il2cppMethodInfo += 1
		System.Int32 2 = 2

		if (local4 > local4)
		else
		endif
        

		if (local4 <= local7)
            goto INSN_1832E37E1
        endif

		INSN_1832E37E1:

		if (local4 <= local7)
            goto INSN_1832E37FB
        endif

		INSN_1832E37FB:

		if (local4 <= local7)
            goto INSN_1832E3817
        endif

		INSN_1832E3817:
		local13 += 4
		 += 16
		 += 4

		if (local4 == local7)

		    if (local13 < m_Length)
		        m_Length -= local13

		        if (local4 > local7)
		        else
		        endif
                
		        local13 += 1
		         += 4

		        if (local4 == local7)
		        endif
                
		        return


