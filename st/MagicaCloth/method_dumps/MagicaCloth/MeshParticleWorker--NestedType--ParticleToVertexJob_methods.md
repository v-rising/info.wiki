Type: ParticleToVertexJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshParticleWorker/ParticleToVertexJob
	System.Void Execute(System.Int32 index)

		if (constant2 == 0)
		endif
        
		ulong local2 = 0
		//UNKNOWN CLASS OFFSET READ HERE
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList
		System.Int64 local5 = this * 68

		if (this <= 1)
            goto INSN_18208092D
        endif

		if (virtualMeshInfoList <= 0)
            goto INSN_18208092D
        endif

		if (this > 32)
            goto INSN_18208092D
        endif

		System.Boolean boolean = .TryGetFirstValue()

		if (boolean == False)
            goto INSN_18208091D
        endif

		if (constant18 <= 2)
            goto INSN_18208042B
        endif
		Unity.Collections.NativeArray`1<System.Int32> teamIdList = this.teamIdList
		System.Int64 local14 = constant16 * 228
		  = local14.
		local5. = constant21
		  = local14.
		local5. = 
		  = local14.
		local5. = constant21
		  = local14.
		local5. = 
		  = local14.
		local5. = constant21
		  = local14.
		local5. = 
		  = local14.
		local5. = constant21
		local5. = 
		  = local14.
		  = local14.
		local5.m_value = constant22
		  = local14.
		local5. = 
		  = local14.
		local5. = constant22
		  = local14.
		local5. = 
		  = local14.
		local5. = constant22
		local5. = 
		local5. = teamIdList

		INSN_18208042B:
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> particlePosList = this.particlePosList
		 += constant15
		local2 += 1

		System.Boolean boolean2 = .TryGetNextValue()

		if (boolean2 != False)
            goto INSN_182080370
        endif

		if (local2 <= 0)
            goto INSN_1820808B5
        endif

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single = float3.z

		Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize()
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> virtualPosList = this.virtualPosList
		System.Single single2 = float32.z
		virtualPosList.m_Length = local2

		Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalize()
		System.Single single3 = float33.z
		  =  * .
		  =  * .
		  =  * .
		  = single * .
		ulong local31 = 0

		..ctor()
		Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> virtualRotList = this.virtualRotList
		index += index
		virtualRotList.m_Buffer = local31
		Unity.Collections.NativeArray`1<System.Byte> virtualVertexFlagList = this.virtualVertexFlagList

		INSN_1820808B5:

		INSN_18208091D:

		INSN_18208092D:
		return


