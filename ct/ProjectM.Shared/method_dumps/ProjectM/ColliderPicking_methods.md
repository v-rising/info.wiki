Type: ColliderPicking


	Generated Pseudocode:

	Declaring Type: ProjectM.ColliderPicking
	static System.Boolean CompareColliders(Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> blobColliderA, Unity.Transforms.Translation colliderTranslationA, Unity.Physics.ChildCollider childColliderB)

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)

		    Unity.Physics.Collider value = .Value

		    Unity.Physics.ColliderType type = value.Type

		    Unity.Physics.Collider* collider = childColliderB.Collider

		    Unity.Physics.ColliderType type2 = collider.Type

		    if (type == type2)
		        System.Single single = childColliderB.<TransformFromChild>k__BackingField.pos.z
		          = colliderTranslationA.

		        Unity.Physics.ColliderType type3 = value.Type

		        if (type3 <= constant14)
		            value += constant15

		            System.Void* unsafePtr = .GetUnsafePtr()

		            Unity.Physics.PolygonCollider polygonCollider = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Unity.Physics.PolygonCollider>(unsafePtr) //(Void* ptr)
		              = polygonCollider.
		              = polygonCollider.
		              = polygonCollider.
		              = polygonCollider.

		            Unity.Physics.Collider* collider2 = childColliderB.Collider

		            Unity.Physics.PolygonCollider polygonCollider2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Unity.Physics.PolygonCollider>()
		              = polygonCollider2.
		              = polygonCollider2.
		              = polygonCollider2.
		              = polygonCollider2.

		            System.Boolean boolean = ProjectM.ColliderPicking.ComparePolygonColliders()
		        else
		            ulong local33 = 0
		        endif
                
		        return local33



	Generated Pseudocode:

	Declaring Type: ProjectM.ColliderPicking
	static System.Boolean ComparePolygonColliders(Unity.Physics.PolygonCollider colliderA, Unity.Physics.PolygonCollider colliderB)

		Unity.Physics.BlobArray/Accessor`1<Unity.Mathematics.float3> vertices = .Vertices

		Unity.Physics.BlobArray/Accessor`1<Unity.Mathematics.float3> vertices2 = .Vertices

		if ( == vertices2)

		    Unity.Physics.BlobArray/Accessor`1<Unity.Physics.Plane> planes = .Planes

		    Unity.Physics.BlobArray/Accessor`1<Unity.Physics.Plane> planes2 = .Planes

		    if ( == planes2)
		        ulong local10 = 0

		        Unity.Physics.BlobArray/Accessor`1<Unity.Mathematics.float3> vertices3 = .Vertices

		        if (vertices3 > 0)

		            Unity.Physics.BlobArray/Accessor`1<Unity.Mathematics.float3> vertices4 = .Vertices

		            Unity.Mathematics.float3 item = .Item

		            Unity.Physics.BlobArray/Accessor`1<Unity.Mathematics.float3> vertices5 = .Vertices

		            Unity.Mathematics.float3 item2 = .Item
		            local10 += 1

		            Unity.Physics.BlobArray/Accessor`1<Unity.Mathematics.float3> vertices6 = .Vertices
		        endif
                

		        Unity.Physics.BlobArray/Accessor`1<Unity.Physics.Plane> planes3 = .Planes

		        if (planes3 <= 0)
                    goto INSN_182D259B7
                endif

		        Unity.Physics.BlobArray/Accessor`1<Unity.Physics.Plane> planes4 = .Planes

		        Unity.Physics.Plane item3 = .Item

		        Unity.Physics.BlobArray/Accessor`1<Unity.Physics.Plane> planes5 = .Planes

		        Unity.Physics.Plane item4 = .Item
		        local10 += 1

		        Unity.Physics.BlobArray/Accessor`1<Unity.Physics.Plane> planes6 = .Planes

		        INSN_182D259B7:
		    else
		        ulong local33 = 0
		    endif
            
		    return local33



	Generated Pseudocode:

	Declaring Type: ProjectM.ColliderPicking
	static System.Boolean AlmostEquals(Unity.Mathematics.float3 valueA, Unity.Mathematics.float3 valueB)
		System.Single single = valueA.z
		System.Single single2 = valueB.z
		return single2



	Generated Pseudocode:

	Declaring Type: ProjectM.ColliderPicking
	static System.Boolean AlmostEquals(Unity.Mathematics.float4 valueA, Unity.Mathematics.float4 valueB)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ColliderPicking
	static System.Boolean TryCreateColliderBlob(Unity.Physics.Authoring.PhysicsShapeAuthoring physicsShape, Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider>& collider)
		ulong local2 = 0
		ulong local3 = 0

		if (physicsShape.m_ShapeType != 4)
		    collider.m_data = local2
		    return local2
		endif
        

		physicsShape.GetPlaneProperties()

		ProjectM.ColliderPicking.GetPlanePoints()

		Unity.Physics.Authoring.PhysicsCategoryTags belongsTo = .BelongsTo

		System.UInt32 value = .Value

		Unity.Physics.Authoring.PhysicsCategoryTags collidesWith = .CollidesWith

		System.UInt32 value2 = .Value
		ulong local18 = 0

		Unity.Physics.Authoring.PhysicsMaterialCoefficient friction = physicsShape.Friction

		[instruction error - managed method being called is null]
		ulong local21 = 0

		if (friction != 0)
            goto INSN_182D26142
        endif

		if (local21 <= )
            goto INSN_182D26145
        endif

		INSN_182D26142:
		ulong local22 = 0

		INSN_182D26145:

		Unity.Physics.Authoring.PhysicsMaterialCoefficient friction2 = physicsShape.Friction

		Unity.Physics.Authoring.PhysicsMaterialCoefficient restitution = physicsShape.Restitution

		System.Boolean isNaN = System.Single.IsNaN(local22) //(Single f)

		if (isNaN != False)
            goto INSN_182D26183
        endif

		if (local21 <= local22)
            goto INSN_182D26186
        endif

		INSN_182D26183:
		ulong local29 = 0

		INSN_182D26186:

		Unity.Physics.Authoring.PhysicsMaterialCoefficient restitution2 = physicsShape.Restitution

		Unity.Physics.CollisionResponsePolicy collisionResponse = physicsShape.CollisionResponse

		.CollisionResponse = collisionResponse

		Unity.Physics.Authoring.CustomPhysicsMaterialTags customTags = physicsShape.CustomTags

		[instruction error - managed method being called is null]

		Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> blobAssetReference = Unity.Physics.PolygonCollider.CreateQuad(local2, local2, local2, local18, local2, local2) //(float3 vertex0, float3 vertex1, float3 vertex2, float3 vertex3, CollisionFilter filter, Material material)
		collider.m_data = blobAssetReference
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ColliderPicking
	static Unity.Physics.Material GetMaterial(Unity.Physics.Authoring.PhysicsShapeAuthoring shape)
		ulong local1 = 0

		Unity.Physics.Authoring.PhysicsMaterialCoefficient friction = il2cppMethodInfo.Friction

		[instruction error - managed method being called is null]
		ulong local6 = 0

		if (friction == 0)

		    if (local6 > friction)
		    endif
            
		endif
        

		Unity.Physics.Authoring.PhysicsMaterialCoefficient friction2 = il2cppMethodInfo.Friction

		Unity.Physics.Authoring.PhysicsMaterialCoefficient restitution = il2cppMethodInfo.Restitution

		[instruction error - managed method being called is null]

		if (restitution != 0)
            goto INSN_182D25A95
        endif

		if (local6 <= restitution)
            goto INSN_182D25A98
        endif

		INSN_182D25A95:
		ulong local13 = 0

		INSN_182D25A98:

		Unity.Physics.Authoring.PhysicsMaterialCoefficient restitution2 = il2cppMethodInfo.Restitution

		Unity.Physics.CollisionResponsePolicy collisionResponse = il2cppMethodInfo.CollisionResponse

		.CollisionResponse = collisionResponse

		Unity.Physics.Authoring.CustomPhysicsMaterialTags customTags = il2cppMethodInfo.CustomTags

		[instruction error - managed method being called is null]
		shape. = local13
		return shape
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ColliderPicking
	static System.Void GetPlanePoints(Unity.Mathematics.float3 center, Unity.Mathematics.float2 size, Unity.Mathematics.quaternion orientation, Unity.Mathematics.float3& vertex0, Unity.Mathematics.float3& vertex1, Unity.Mathematics.float3& vertex2, Unity.Mathematics.float3& vertex3)
		  = orientation.
		System.Single local7 =  * 0.5
		System.Single single = center.z
		System.Single local10 =  * -0.5
		vertex0.z = single
		System.Single single2 = center.z
		System.Single local12 =  * 0.5
		  = orientation.
		System.Single local13 = local7 * -0.5
		center.z = single2
		  = orientation.
		System.Single single3 = center.z
		center.z = single3

		[instruction error - managed method being called is null]
		  = single3.
		System.Single single4 = center.z
		center.z = single4
		return


