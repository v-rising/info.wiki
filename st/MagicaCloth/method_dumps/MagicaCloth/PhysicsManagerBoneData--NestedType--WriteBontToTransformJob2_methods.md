Type: WriteBontToTransformJob2


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerBoneData/WriteBontToTransformJob2
	System.Void Execute(System.Int32 index, UnityEngine.Jobs.TransformAccess transform)

		if (constant1 == 0)
		endif
        

		if (index >= )
            goto INSN_18208DE9F
        endif

		if (this == 0)
            goto INSN_18208DE9F
        endif

		if ( == 32)
            goto INSN_18208DE9F
        endif
		index += index
		Unity.Collections.NativeArray`1<System.Int32> boneParentIndexList = this.boneParentIndexList

		if ( >= 0)
            goto INSN_18208DE2B
        endif

		[instruction error - managed method being called is null]
		System.Int32 m_Length = boneParentIndexList.m_Length

		transform.set_position()

		[instruction error - managed method being called is null]

		transform.set_rotation()

		INSN_18208DE2B:

		[instruction error - managed method being called is null]
		  = m_Length.

		transform.set_localPosition()

		[instruction error - managed method being called is null]

		transform.set_localRotation()

		INSN_18208DE9F:
		return


