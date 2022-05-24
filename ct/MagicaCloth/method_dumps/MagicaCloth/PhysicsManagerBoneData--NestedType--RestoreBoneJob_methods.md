Type: RestoreBoneJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData/RestoreBoneJob
	System.Void Execute(System.Int32 index, UnityEngine.Jobs.TransformAccess transform)
		ulong local4 = 0
		System.Boolean local6 = constant4 > local4

		if (local6 == constant5)
		    Unity.Collections.NativeArray`1<Unity.Mathematics.float3> restoreBoneLocalPosList = this.restoreBoneLocalPosList

		    [instruction error - managed method being called is null]
		    System.Int32 m_Length = restoreBoneLocalPosList.m_Length

		    transform.set_localPosition()
		    index += index

		    [instruction error - managed method being called is null]

		    transform.set_localRotation()
		endif
        
		return


