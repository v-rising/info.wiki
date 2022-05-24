Type: EdgeCollisionCalcJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.EdgeCollisionConstraint/EdgeCollisionCalcJob
	System.Void Execute(System.Int32 index)
		Unity.Collections.NativeArray`1<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData> local2 = this.dataList

		if ( != 0)
		    Unity.Collections.NativeArray`1<MagicaCloth.EdgeCollisionConstraint/GroupData> local3 = this.groupDataList
		    Unity.Collections.NativeArray`1<System.Int16> local4 = this.groupIndexList
		    System.Int64 local5 = index * 76

		    if (constant6 != 0)

		        if (local4 != 0)
		            System.Int64 local6 = local4 * 228
		              = local6.
		            index. = constant10
		              = local6.
		            index. = 
		              = local6.
		            index. = constant10
		              = local6.
		            index. = 
		              = local6.
		            index. = constant10
		              = local6.
		            index. = 
		            index. = constant10
		              = local6.
		            index. = constant10



	Generated Pseudocode:

	Declaring Type: MagicaCloth.EdgeCollisionConstraint/EdgeCollisionCalcJob
	System.Boolean SphereColliderDetection(Unity.Mathematics.float3 nextpos0, Unity.Mathematics.float3 nextpos1, Unity.Mathematics.float3& corr0, Unity.Mathematics.float3& corr1, System.Single radius, System.Int32 cindex)
		System.Single single = nextpos0.z

		[instruction error - managed method being called is null]

		if (single == 0)
		endif
        

		[instruction error - managed method being called is null]
		ulong local17 = 0

		if (single != 0)
            goto INSN_183BF0F03
        endif

		if (local17 <= 0x3F800000)
            goto INSN_183BF0F06
        endif

		INSN_183BF0F03:

		INSN_183BF0F06:

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single2 = float3.z

		if (local17 > 0x3F800000)
            goto INSN_183BF1017
        endif

		INSN_183BF1017:

		if (local17 > 0x3F800000)
            goto INSN_183BF10F0
        endif

		INSN_183BF10F0:

		if (1 == 0)
            goto INSN_183BF11D3
        endif
		local29 = local30
		System.Single single3 = corr0.z
		corr0.z = single3

		INSN_183BF11D3:

		if (True == 0)
            goto INSN_183BF123C
        endif
		local29 = local30
		float3.z = single2

		INSN_183BF123C:
		return True



	Generated Pseudocode:

	Declaring Type: MagicaCloth.EdgeCollisionConstraint/EdgeCollisionCalcJob
	System.Boolean CapsuleColliderDetection(Unity.Mathematics.float3 nextpos0, Unity.Mathematics.float3 nextpos1, Unity.Mathematics.float3& corr0, Unity.Mathematics.float3& corr1, System.Single radius, System.Int32 cindex, Unity.Mathematics.float3 dir)
		this += this
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> boneSclList = this.boneSclList
		  =  * .
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> radiusList = this.radiusList
		System.Single single = nextpos1.z

		System.Single single2 = MagicaCloth.MathUtility.ClosestPtSegmentSegment()

		[instruction error - managed method being called is null]
		System.Int32 m_Length = radiusList.m_Length

		[instruction error - managed method being called is null]
		  = m_Length.

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single3 = float3.z
		System.Single single4 = nextpos0.z
		System.Single single5 = float3.z

		System.Boolean boolean = MagicaCloth.MathUtility.IntersectPointPlane()
		System.Single single6 = nextpos1.z
		System.Single single7 = float3.z

		System.Boolean boolean2 = MagicaCloth.MathUtility.IntersectPointPlane()

		if (boolean != False)
		    System.Single single8 = nextpos0.z
		    System.Single single9 = corr0.z
		    corr0.z = boolean2
		endif
        

		if (boolean2 == False)
            goto INSN_183BF0674
        endif
		System.Single single10 = nextpos1.z

		INSN_183BF0674:
		return boolean2


