Type: RigidBodyAccessors


	Generated Pseudocode:

	Declaring Type: ProjectM.RigidBodyAccessors
	static ProjectM.RigidBodyAccessors/ChunkData GetChunkData(ProjectM.RigidBodyAccessors& accessors, Unity.Entities.ArchetypeChunk& chunk)
		  = chunk.

		System.Boolean boolean = il2cppMethodInfo.Has<Unity.Physics.PhysicsCollider>()
		  = chunk.

		System.Boolean boolean2 = il2cppMethodInfo.Has<Unity.Physics.PhysicsCustomTags>()

		System.Boolean boolean3 = il2cppMethodInfo.Has<Unity.Transforms.Parent>()
		  = chunk.

		System.Boolean boolean4 = il2cppMethodInfo.Has<Unity.Transforms.LocalToWorld>()
		  = chunk.

		System.Boolean boolean5 = il2cppMethodInfo.Has<Unity.Transforms.Translation>()
		  = chunk.

		System.Boolean boolean6 = il2cppMethodInfo.Has<Unity.Transforms.Rotation>()
		  = chunk.

		Unity.Collections.NativeArray`1<Unity.Physics.PhysicsCollider> nativeArray = il2cppMethodInfo.GetNativeArray<Unity.Physics.PhysicsCollider>()
		  = chunk.

		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray2 = il2cppMethodInfo.GetNativeArray<Unity.Transforms.LocalToWorld>()
		  = chunk.

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray3 = il2cppMethodInfo.GetNativeArray<Unity.Transforms.Translation>()
		  = chunk.

		Unity.Collections.NativeArray`1<Unity.Transforms.Rotation> nativeArray4 = il2cppMethodInfo.GetNativeArray<Unity.Transforms.Rotation>()

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray5 = il2cppMethodInfo.GetNativeArray()
		  = chunk.

		Unity.Collections.NativeArray`1<Unity.Physics.PhysicsCustomTags> nativeArray6 = il2cppMethodInfo.GetNativeArray<Unity.Physics.PhysicsCustomTags>()
		accessors.EntityType = constant31
		accessors. = 
		accessors. = constant31
		accessors. = 
		accessors. = constant31
		accessors. = 
		return accessors



	Generated Pseudocode:

	Declaring Type: ProjectM.RigidBodyAccessors
	static Unity.Physics.RigidBody CreateRigidBody(ProjectM.RigidBodyAccessors/ChunkData& chunkData, System.Int32 index)
		Unity.Mathematics.RigidTransform identity = Unity.Mathematics.RigidTransform.identity
		  = .

		if ( == 0)

		    if ( == 0)

		        if ( != 0)
		              = index.

		            Unity.Mathematics.float3 position = il2cppMethodInfo.Position
		        else
		              = index.
		        endif
                

		        if ( != 0)
                    goto INSN_1812144B9
                endif

		        if ( == 0)
                    goto INSN_18121452B
                endif
		          = index.

		        INSN_1812144B9:
		          = index.
		        il2cppMethodInfo += il2cppMethodInfo
		    else

		        if ( != 0)
		              = index.
		            Unity.Mathematics.RigidTransform identity2 = Unity.Mathematics.RigidTransform.identity
		        endif
                
		        ulong local10 = 0

		        if (constant17 == local10)
                    goto INSN_18121454D
                endif
		          = index.

		        INSN_18121454D:
		          = index.

		        if ( == 0)
                    goto INSN_18121456D
                endif
		          = index.

		        INSN_18121456D:
		        chunkData.HasChunkPhysicsColliderType = 
		        chunkData.ChunkColliders.m_Length = 
		        chunkData.ChunkLocalToWorlds.m_Length = 
		        return chunkData



	Generated Pseudocode:

	Declaring Type: ProjectM.RigidBodyAccessors
	static Unity.Physics.RigidBody CreateRigidBody(ProjectM.RigidBodyAccessors/EntityAccessors& entityAccessors, Unity.Entities.Entity entity)
		ulong local2 = 0
		Unity.Mathematics.RigidTransform identity = Unity.Mathematics.RigidTransform.identity
		  = .

		System.Boolean boolean = entity.HasComponent()

		if (boolean == False)

		    System.Boolean boolean2 = entity.HasComponent()

		    if (boolean2 == False)

		        System.Boolean boolean3 = entity.HasComponent()

		        if (boolean3 == False)
                    goto INSN_1812147AB
                endif

		        T item = .Item
		          = .
		          = .
		          = .

		        Unity.Mathematics.float3 position = .Position
		    else

		        T item2 = .Item
		    endif
            
		      = .

		    INSN_1812147AB:

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 != False)
                goto INSN_181214831
            endif

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_1812148D0
            endif

		    T item3 = .Item
		      = .
		      = .
		      = .

		    INSN_181214831:

		    T item4 = .Item
		else

		    System.Boolean boolean6 = entity.HasComponent()

		    if (boolean6 == False)
                goto INSN_1812148D0
            endif

		    T item5 = entity.Item
		      = .
		      = .
		      = .
		endif
        

		INSN_1812148D0:
		ulong local25 = 0

		System.Boolean boolean7 = entity.HasComponent()

		if (boolean7 == False)
            goto INSN_181214919
        endif

		Unity.Physics.PhysicsCollider item6 = entity.Item

		INSN_181214919:

		System.Boolean boolean8 = entity.HasComponent()

		if (boolean8 == False)
            goto INSN_181214955
        endif

		Unity.Physics.PhysicsCustomTags item7 = entity.Item

		INSN_181214955:
		ulong local31 = 0
		entityAccessors.GetParent = item6
		entityAccessors. = 0
		entityAccessors.GetPhysicsCollider = local24
		return entityAccessors


