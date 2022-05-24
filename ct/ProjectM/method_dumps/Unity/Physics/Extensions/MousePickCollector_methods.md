Type: MousePickCollector


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickCollector
	System.Boolean get_EarlyOutOnFirstHit()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickCollector
	System.Single get_MaxFraction()
		System.Single MaxFraction = this.<MaxFraction>k__BackingField
		return MaxFraction



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickCollector
	System.Void set_MaxFraction(System.Single value)
		this.<MaxFraction>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickCollector
	System.Int32 get_NumHits()
		System.Int32 NumHits = this.<NumHits>k__BackingField
		return NumHits



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickCollector
	System.Void set_NumHits(System.Int32 value)
		this.<NumHits>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickCollector
	Unity.Physics.RaycastHit get_Hit()
		this.IgnoreTriggers = 
		this.Bodies.m_Length = 
		this.<NumHits>k__BackingField = 
		return this



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickCollector
	System.Void .ctor(System.Single maxFraction, Unity.Collections.NativeArray`1<Unity.Physics.RigidBody> rigidBodies, System.Int32 numDynamicBodies)
		ulong local4 = 0
		this.m_ClosestHit = local4
		this.m_ClosestHit.<ColliderKey>k__BackingField = local4
		this.m_ClosestHit.<Material>k__BackingField.Friction = local4
		this.m_ClosestHit.<Entity>k__BackingField = local4
		this.m_ClosestHit.<Position>k__BackingField = local4
		this.m_ClosestHit.<Position>k__BackingField.z = local4
		this.m_ClosestHit.<SurfaceNormal>k__BackingField.y = local4
		this.<MaxFraction>k__BackingField = maxFraction
		this.<NumHits>k__BackingField = local4
		this.Bodies = constant1
		this.NumDynamicBodies = numDynamicBodies
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.MousePickCollector
	System.Boolean AddHit(Unity.Physics.RaycastHit hit)
		System.Single MaxFraction = this.<MaxFraction>k__BackingField
		ulong local3 = 0

		UnityEngine.Assertions.Assert.IsTrue()
		System.Int32 RigidBodyIndex = hit.<RigidBodyIndex>k__BackingField
		System.Boolean local6 = RigidBodyIndex < this.NumDynamicBodies

		if (constant12 != 0)
		    local3 += local3

		    if (local6 != False)

		        System.Boolean isTrigger = Unity.Physics.Extensions.ColliderUtils.IsTrigger()
		        System.Boolean local11 = isTrigger == False
		    endif
            
		endif
        

		if (local6 == False)
            goto INSN_1835D35EE
        endif
		this.<NumHits>k__BackingField = 1
		System.Int64 local12 = 1
		System.Single friction = hit.<Material>k__BackingField.Friction
		this.m_ClosestHit = constant19
		Unity.Mathematics.float3 Position = hit.<Position>k__BackingField
		this.m_ClosestHit.<Material>k__BackingField.Friction = friction
		this.m_ClosestHit.<Position>k__BackingField = Position
		this.<MaxFraction>k__BackingField = constant5
		return local12

		INSN_1835D35EE:
		ulong local15 = 0
		return local15


