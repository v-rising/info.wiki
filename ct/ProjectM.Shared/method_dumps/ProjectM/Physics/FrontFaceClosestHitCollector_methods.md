Type: FrontFaceClosestHitCollector


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.FrontFaceClosestHitCollector
	System.Boolean get_EarlyOutOnFirstHit()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.FrontFaceClosestHitCollector
	System.Single get_MaxFraction()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.FrontFaceClosestHitCollector
	System.Void set_MaxFraction(System.Single value)
		this.<MaxFraction>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.FrontFaceClosestHitCollector
	System.Int32 get_NumHits()
		System.Int32 NumHits = this.<NumHits>k__BackingField
		return NumHits



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.FrontFaceClosestHitCollector
	System.Void set_NumHits(System.Int32 value)
		this.<NumHits>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.FrontFaceClosestHitCollector
	System.Void .ctor(Unity.Collections.NativeSlice`1<Unity.Physics.RigidBody> bodies, Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>& hits)
		this.Bodies = constant1
		this.Hits = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.FrontFaceClosestHitCollector
	System.Boolean AddHit(Unity.Physics.RaycastHit hit)
		System.Single friction = hit.<Material>k__BackingField.Friction
		Unity.Mathematics.float3 Position = hit.<Position>k__BackingField

		System.Boolean isFrontFaceHit = this.IsFrontFaceHit()

		if (isFrontFaceHit != False)
		    this.<MaxFraction>k__BackingField = constant7

		    .Add()
		    return True
		endif
        
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.FrontFaceClosestHitCollector
	System.Boolean IsFrontFaceHit(Unity.Physics.RaycastHit hit)
		ulong local2 = 0
		ulong local5 = 0

		T item = .Item
		  = .
		  = .

		Unity.Physics.Collider value = .Value

		System.Boolean leaf = value.GetLeaf()

		if (leaf != False)

		    Unity.Physics.Collider* collider = value.Collider

		    Unity.Physics.ColliderType type = collider.Type

		    if (type != constant15)

		        if (type != constant16)
		            return True
		        endif
                

		        Unity.Physics.Collider* collider2 = collider.Collider

		        Unity.Physics.BlobArray/Accessor`1<Unity.Physics.Plane> planes = .Planes
		        ulong local21 = 0

		        Unity.Physics.Plane item2 = .Item

		        [instruction error - managed method being called is null]
		          = item2.
		          =  * .
		          =  * .
		          =  * .
		          =  * .
		        System.Single single = hit.<SurfaceNormal>k__BackingField.z
		        ulong local28 = 0

		        if (item2 == 0)
                    goto INSN_1829D8086
                endif

		        if (item2 != 0)
                    goto INSN_1829D8088
                endif

		        INSN_1829D8086:
		        ulong local29 = 0

		        INSN_1829D8088:
		        return local29
		    endif
            
		    ulong local30 = 0
		    return local30


