Type: RotateArrayJob`1


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RotateArrayJob`1
	System.Void Execute()
		ProjectM.Terrain.OrthogonalRotation rotation = this.Rotation
		System.Int32 local4 = rotation.value__

		ProjectM.Shared.RotateArrayJob`1<T>.RotateArray()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RotateArrayJob`1
	static System.Void RotateArray(Unity.Collections.NativeArray`1<T> array, Unity.Mathematics.int2 arrayDimensions, ProjectM.Terrain.OrthogonalRotation rotation)

		if (rotation > 90)

		    if (rotation == 180)
		    else

		        if (rotation == 270)
		        else
		        endif
                

		        ProjectM.Shared.RotateArrayJob`1<T>.Rotate90()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RotateArrayJob`1
	static System.Void Rotate90(Unity.Collections.NativeArray`1<T> array, Unity.Mathematics.int2 arrayDimensions)
		System.Int32 m_Length = array.m_Length
		Unity.Mathematics.int2 local4 = arrayDimensions * arrayDimensions

		if (local4 == m_Length)
		    System.Int64 local5 = 1
		    System.UInt32 local6 = local5 + 1

		    ..ctor()

		    array.CopyTo()
		    ulong local9 = 0

		    if (arrayDimensions > 0)

		        while (arrayDimensions > 0)
		            System.Int32 local10 = arrayDimensions.x
		            System.Int32 local11 = arrayDimensions.x
		            local9 += local9
		             += local9
		             += constant4
		            local10 += local10
		            System.Int32 2 = 2
		             += local10

		            while (arrayDimensions == 0)
		                local9 += 1
		                local9 += arrayDimensions
		            endwhile
                    
		            goto INSN_1849A45C0
                    
		            throw new System.MissingMethodException()
		            return
		        endif
                
		        System.ArgumentException argumentException = new System.ArgumentException()

		        argumentException..ctor("Surface Buffer did not contain correct amount of elements!") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RotateArrayJob`1
	static System.Void Rotate270(Unity.Collections.NativeArray`1<T> array, Unity.Mathematics.int2 arrayDimensions)
		System.Int32 m_Length = array.m_Length
		Unity.Mathematics.int2 local4 = arrayDimensions * arrayDimensions

		if (local4 == m_Length)
		    System.Int64 local5 = 1
		    System.UInt32 local6 = local5 + 1

		    ..ctor()

		    array.CopyTo()
		    ulong local9 = 0

		    if (arrayDimensions > 0)
		        System.Int32 local10 = arrayDimensions.x

		        while (arrayDimensions > 0)
		            local9 += local9
		            System.Int32 local11 = arrayDimensions.x
		            local11 += local11
		            System.Int32 local12 = arrayDimensions.x
		            System.Int32 2 = 2
		            local5.m_value = local8
		            local5 += local11

		            while (arrayDimensions == 0)
		                local9 += 1
		                local9 += arrayDimensions
		            endwhile
                    
		            goto INSN_1849A3AFF
                    
		        endif
                
		        throw new System.MissingMethodException()
		        return
		    endif
            
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor("Surface Buffer did not contain correct amount of elements!") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.RotateArrayJob`1
	static System.Void Rotate180(Unity.Collections.NativeArray`1<T> array, Unity.Mathematics.int2 arrayDimensions)
		System.Int32 m_Length = array.m_Length
		ulong local3 = 0
		Unity.Mathematics.int2 local4 = arrayDimensions * arrayDimensions

		if (local4 == m_Length)
		    System.Int64 local5 = 1
		    System.UInt32 local6 = local5 + 1

		    ..ctor()

		    array.CopyTo(local3) //(NativeArray`1 array)
		    ulong local8 = 0

		    if (arrayDimensions > 0)
		        ulong local9 = 0
		        ulong local10 = 0

		        if (arrayDimensions > 0)
		            local9 += local9
		            System.Int32 2 = 2
		            System.Int32 local11 = arrayDimensions.x
		            local11 -= local8
		            System.Int32 local12 = local11 * arrayDimensions
		            local12 -= local10
		            local10 += 1
		        endif
                
		        local8 += 1
		        local9 += arrayDimensions
		    endif
            
		    throw new System.MissingMethodException()
		    return
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("Surface Buffer did not contain correct amount of elements!") //(String message)


