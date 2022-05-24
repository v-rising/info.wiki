Type: CollisionJob


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderCollisionConstraint/CollisionJob
	System.Void Execute(System.Int32 index)
		Unity.Collections.NativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> local2 = this.flagList

		if (local2 > 1)

		    if (local2 <= 6)

		        if (local2 <= 16)
		            Unity.Collections.NativeArray`1<System.Int32> local3 = this.teamIdList
		            System.Int64 local4 = local3 * 228
		              = local4.
		            this.localPosList.m_Length = constant6
		              = local4.
		            this.localPosList.m_Length = 
		              = local4.
		            this.localPosList.m_Length = constant6
		              = local4.
		            this.localPosList.m_Length = 
		              = local4.
		            this.localPosList.m_Length = constant6
		              = local4.
		            this.localPosList.m_Length = 
		            this.localPosList.m_Length = constant6
		              = local4.
		            this.localPosList.m_Length = constant6



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderCollisionConstraint/CollisionJob
	System.Single SphereColliderDetection(Unity.Mathematics.float3& nextpos, Unity.Mathematics.float3 basepos, System.Single radius, System.Int32 cindex, Unity.Mathematics.float3& normal)

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		  =  * .
		System.Single single = float3.z
		float3.z = single

		System.Single single2 = MagicaCloth.MathUtility.IntersectPointPlaneDist()
		return single2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderCollisionConstraint/CollisionJob
	System.Single CapsuleColliderDetection(Unity.Mathematics.float3& nextpos, Unity.Mathematics.float3 basepos, System.Single radius, System.Int32 cindex, Unity.Mathematics.float3 dir, Unity.Mathematics.float3& normal)
		basepos += basepos
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> nextPosList = this.nextPosList
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> boneSclList = this.boneSclList
		ulong local11 = 0
		  = boneSclList * .
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> radiusList = this.radiusList
		  = boneSclList * .
		  = nextpos * .
		Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion> rotList = this.rotList
		System.Single single = nextpos.z

		[instruction error - managed method being called is null]

		if (single == 0)
		else
		endif
        

		[instruction error - managed method being called is null]
		ulong local18 = 0

		if (single != 0)
            goto INSN_18207AD52
        endif

		if (local18 <= 0x3F800000)
            goto INSN_18207AD62
        endif

		INSN_18207AD52:
		ulong local19 = 0

		INSN_18207AD62:
		  = local19 * .
		System.Single single2 = nextpos.z
		  = local19 * .
		  = nextpos * .

		[instruction error - managed method being called is null]
		  = single2.

		[instruction error - managed method being called is null]
		System.Int32 m_Length = radiusList.m_Length

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single3 = float3.z
		float3.z = single3
		System.Single single4 = nextpos.z

		System.Single single5 = MagicaCloth.MathUtility.IntersectPointPlaneDist()
		return single5



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderCollisionConstraint/CollisionJob
	System.Single PlaneColliderDetection(Unity.Mathematics.float3& nextpos, System.Single radius, System.Int32 cindex, Unity.Mathematics.float3& normal)
		cindex += cindex
		ulong local7 = 0
		Unity.Collections.NativeArray`1<Unity.Mathematics.float3> nextPosList = this.nextPosList
		System.Single single = nextpos.z

		System.Single single2 = MagicaCloth.MathUtility.IntersectPointPlaneDist()
		return single2


