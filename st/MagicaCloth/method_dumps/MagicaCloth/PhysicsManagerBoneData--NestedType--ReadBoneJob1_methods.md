Type: ReadBoneJob1


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData/ReadBoneJob1
	System.Void Execute(System.Int32 index, UnityEngine.Jobs.TransformAccess transform)
		ulong local6 = 0
		System.Boolean local7 = constant7 > local6

		if (constant7 == local6)
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> bonePosList = this.bonePosList
		    bonePosList.m_Length = index
		    index += index
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> boneRotList = this.boneRotList
		    boneRotList.m_Buffer = 
		else

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z

		    [instruction error - managed method being called is null]
		      = single.

		    UnityEngine.Quaternion rotation = .rotation

		    [instruction error - managed method being called is null]
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> basePosList = this.basePosList
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList
		    index += index

		    if ( == 0)
		        basePosList.m_Length = 
		        baseRotList.m_Buffer = constant21

		        if ( > 0)
		        else
		        endif
                

		        Unity.Mathematics.quaternion quaternion = Unity.Mathematics.math.normalize()
		        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> bonePosList2 = this.bonePosList
		        bonePosList2.m_Length = local27
		        Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> boneRotList2 = this.boneRotList
		        boneRotList2.m_Buffer = constant31
		        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> futurePosList = this.futurePosList
		        futurePosList.m_Length = local27
		    else
		        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> bonePosList3 = this.bonePosList
		        basePosList.m_Length = 
		        baseRotList.m_Buffer = constant21
		        bonePosList3.m_Length = 
		        Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> boneRotList3 = this.boneRotList
		        boneRotList3.m_Buffer = constant21
		        Unity.Collections.NativeArray`1<Unity.Mathematics.float3> futurePosList2 = this.futurePosList
		        futurePosList2.m_Length = 
		    endif
            
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> futureRotList = this.futureRotList
		    futureRotList.m_Buffer = constant21

		    UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		      = .
		    ulong local51 = 0

		    local51..ctor()
		    ulong local55 = 0

		    Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.math.mul()
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> boneSclList = this.boneSclList
		    System.Single single2 = float4x42.c2.z
		    boneSclList.m_Length = single2
		endif
        

		if ( == 0)
            goto INSN_182083A50
        endif

		if (local55 <= 0)
            goto INSN_182083A41
        endif

		if (constant63 <= 0)
            goto INSN_182083A50
        endif

		INSN_182083A41:
		Unity.Collections.NativeArray`1<System.Byte> boneFlagList = this.boneFlagList
		index.m_value = 

		INSN_182083A50:
		return


