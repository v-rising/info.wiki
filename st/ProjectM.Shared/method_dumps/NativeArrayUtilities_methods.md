Type: NativeArrayUtilities


	Generated Pseudocode:

	Declaring Type: NativeArrayUtilities
	static System.Void ClearTileArrayBounds(Unity.Collections.NativeArray`1<T> array, ProjectM.BoundsMinMax arrayBounds, Unity.Mathematics.int2 arraySize)

		System.Boolean isCreated = array.IsCreated

		if (isCreated != False)
		    Unity.Mathematics.int2 local4 = arraySize * arraySize

		    if (local4 != 0)
                goto INSN_181F04280
            endif
		    System.Boolean local6 = local4 > arraySize
		    System.Boolean local7 = local4 > arraySize

		    if (local4 != 0)
                goto INSN_181F04280
            endif
		      = local4.
		    System.Int32 local8 = local4.x
		      = local4.

		    if (il2cppMethodInfo < local4)
		        System.Int32 local9 = arraySize.x
		        System.Int32 local10 = local9 * il2cppMethodInfo
		        System.Int32 local12 = local8 * local8
		        local12 += local4

		        Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemClear()
		        il2cppMethodInfo += 1
		        local10 += arraySize
		    endif
            
		    return
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("ClearTileArrayBounds: Array.IsCreated == false") //(String message)

		INSN_181F04280:
		System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		argumentOutOfRangeException..ctor("ClearTileArrayBounds: Bounds outside of area") //(String paramName)



	Generated Pseudocode:

	Declaring Type: NativeArrayUtilities
	static System.Void CopyWithinBounds(Unity.Collections.NativeArray`1<T> src, Unity.Collections.NativeArray`1<T> dst, ProjectM.BoundsMinMax& arrayBounds, Unity.Mathematics.int2 arraySize)

		Unity.Mathematics.int2 size = arrayBounds.GetSize()
		return



	Generated Pseudocode:

	Declaring Type: NativeArrayUtilities
	static System.Void CopyArrayArea(Unity.Collections.NativeArray`1<T> src, Unity.Mathematics.int2 srcStart, Unity.Mathematics.int2 srcArraySize, Unity.Collections.NativeArray`1<T> dst, Unity.Mathematics.int2 dstStart, Unity.Mathematics.int2 dstArraySize, Unity.Mathematics.int2 copyAreaSize)

		System.Boolean local7 = src.IsCreated

		if (local7 != False)

		    System.Boolean local8 = dst.IsCreated

		    if (local8 == False)
                goto INSN_181F04E70
            endif
		    Unity.Mathematics.int2 local9 = srcArraySize * srcArraySize

		    if ( != local9)
                goto INSN_181F04E27
            endif
		    Unity.Collections.NativeArray`1<T> local10 = src * src

		    if ( != local10)
                goto INSN_181F04DDE
            endif
		    ulong local11 = 0
		    srcStart += dst
		    System.Boolean local12 = constant2 > srcArraySize
		    System.Boolean local13 = dst > srcArraySize

		    if (srcArraySize != 0)
                goto INSN_181F04D95
            endif
		    srcArraySize += dst
		    System.Boolean local14 = constant2 > src
		    System.Boolean local15 = dst > src

		    if (src != 0)
                goto INSN_181F04D4C
            endif
		    System.Boolean local16 = dst == 0
		    System.Boolean local17 = dst == 0

		    if (dst != 0)

		        if (src == 0)


