Type: SurfaceUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceUtilities
	static System.Byte GetDominantChannel(UnityEngine.Color32 color)
		System.Int32 local1 = color.rgba

		System.Byte byte = System.Math.Max(local1, local1) //(Byte val1, Byte val2)

		System.Byte byte2 = System.Math.Max(local1, byte) //(Byte val1, Byte val2)
		byte = byte2

		System.Byte byte3 = System.Math.Max(local1, byte) //(Byte val1, Byte val2)

		if (local1 != byte3)

		    if (local1 != byte3)
		        System.Boolean local8 = local1 != byte3
		    else
		    else
		        ulong local10 = 0
		    endif
            
		    return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceUtilities
	static System.Byte GetWeakestChannel(UnityEngine.Color32 color, System.Boolean includeEmptyChannels)
		System.Int32 local2 = color.rgba

		if (includeEmptyChannels == False)
		    System.Int64 local3 = 255

		    if (local2 != 0)

		        System.Int32 int32 = System.Math.Min(local3, local2) //(Int32 val1, Int32 val2)
		    endif
            

		    if (local2 == 0)
                goto INSN_18111A612
            endif

		    System.Int32 int322 = System.Math.Min(local3, local2) //(Int32 val1, Int32 val2)

		    INSN_18111A612:

		    if (local2 == 0)
                goto INSN_18111A64A
            endif

		    System.Int32 int323 = System.Math.Min(int322, local2) //(Int32 val1, Int32 val2)
		    int322 = int323

		    INSN_18111A64A:

		    if (local2 == 0)
                goto INSN_18111A6E6
            endif

		    System.Int32 int324 = System.Math.Min(int322, local2) //(Int32 val1, Int32 val2)
		    int322 = int324
		else

		    System.Byte byte = System.Math.Min(local2, local2) //(Byte val1, Byte val2)

		    System.Byte byte2 = System.Math.Min(local2, byte) //(Byte val1, Byte val2)
		    byte = byte2

		    System.Byte byte3 = System.Math.Min(local2, byte) //(Byte val1, Byte val2)
		endif
        

		if (local2 == byte3)
            goto INSN_18111A72C
        endif

		if (local2 == byte3)
            goto INSN_18111A71A
        endif
		System.Boolean local18 = local2 != byte3
		return local18

		INSN_18111A71A:
		System.Int64 local19 = 1
		return local19

		INSN_18111A72C:
		ulong local20 = 0
		return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceUtilities
	static System.Void NormalizeRGBA(UnityEngine.Color32& color)
		System.Byte byte = color.a
		System.Byte byte2 = color.g
		System.Byte byte3 = color.b
		 += byte2
		 += byte3
		 += byte
		System.Single local5 =  * 255
		color.a = constant1
		System.Single local7 = local5 * 255
		color.b = constant1
		System.Single local9 = local7 * 255
		System.Byte byte4 = color.a
		byte4 -= constant1
		color.g = constant1
		color.rgba = byte4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceUtilities
	static System.Void NormalizeRGB(UnityEngine.Color32& color)
		System.Byte byte = color.b
		System.Byte byte2 = color.g
		 += byte2
		 += byte
		System.Single local4 =  * 255
		color.b = constant1
		System.Single local6 = local4 * 255
		System.Byte byte3 = color.b
		byte3 -= color
		color.g = color
		color.rgba = byte3
		return


