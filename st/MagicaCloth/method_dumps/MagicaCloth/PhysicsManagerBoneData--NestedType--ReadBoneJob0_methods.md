Type: ReadBoneJob0


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData/ReadBoneJob0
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
		    index += index
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> bonePosList2 = this.bonePosList
		    bonePosList2.m_Length = local22
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> boneRotList2 = this.boneRotList
		    boneRotList2.m_Buffer = constant20
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> basePosList = this.basePosList
		    basePosList.m_Length = local22
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> baseRotList = this.baseRotList
		    baseRotList.m_Buffer = constant20
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> futurePosList = this.futurePosList
		    futurePosList.m_Length = local22
		    Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> futureRotList = this.futureRotList
		    futureRotList.m_Buffer = constant20

		    UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		      = .
		    ulong local39 = 0

		    local39..ctor()

		    Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.math.mul()
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> boneSclList = this.boneSclList
		    System.Single single2 = float4x42.c2.z
		    boneSclList.m_Length = single2
		endif
        

		if ( == 0)
            goto INSN_1820834C3
        endif

		if ( <= 0)
            goto INSN_1820834B4
        endif

		if (constant51 <= 0)
            goto INSN_1820834C3
        endif

		INSN_1820834B4:
		Unity.Collections.NativeArray`1<System.Byte> boneFlagList = this.boneFlagList
		index.m_value = 

		INSN_1820834C3:
		return


