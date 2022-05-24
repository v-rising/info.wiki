Type: PostUpdatePhysicsJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerCompute/PostUpdatePhysicsJob
	System.Void Execute(System.Int32 index)
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = this.flagList

		if (index > 1)
		    Unity.Collections.NativeArray`1<System.Int32> teamIdList = this.teamIdList
		    System.Int64 local4 = quaternion * 228
		      = local4.
		      = local4.
		      = local4.
		      = local4.
		      = local4.
		      = local4.
		      = local4.
		      = local4.
		      = local4.
		      = local4.
		      = local4.
		      = local4.
		      = local4.
		    index += index

		    if (index > 6)
		        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> oldPosList = this.oldPosList
		        oldPosList.m_Length = 0
		        Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> oldRotList = this.oldRotList
		        oldRotList.m_Buffer = constant8
		    else
		        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> localPosList = this.localPosList
		        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> oldPosList2 = this.oldPosList

		        Unity.Mathematics.quaternion quaternion = Unity.Mathematics.math.normalize()
		        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> oldSlowPosList = this.oldSlowPosList
		        oldSlowPosList.m_Length = localPosList
		    endif
            

		    Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.math.normalize()
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> posList = this.posList
		    posList.m_Length = localPosList
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> rotList = this.rotList
		    rotList.m_Buffer = constant32
		endif
        
		return


