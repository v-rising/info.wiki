Type: UpdateRigidBodyRegistration


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateStaticPhysicsBodiesSystem/UpdateRigidBodyRegistration
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 104 = 104
		Unity.Entities.ComponentTypeHandle`1<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex> bodyIndexType = this.BodyIndexType
		ulong local6 = 0

		Unity.Collections.NativeArray`1<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex> nativeArray = .GetNativeArray<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    System.Int64 local13 = 1

		    if (constant12 != 0xFFFFFFFFFFFFFFFF)
		    endif
            
		    local9 += 1

		    System.Int32 count2 = chunk.Count
		    System.Int64 local17 = 0

		    if (local13 == 0)
                goto INSN_1810010EC
            endif

		    ProjectM.RigidBodyAccessors/ChunkData chunkData = ProjectM.RigidBodyAccessors.GetChunkData()
		    System.Int32 m_Length = chunkData.ChunkColliders.m_Length
		    System.Int32 m_Length2 = chunkData.ChunkEntities.m_Length

		    System.Int32 count3 = chunk.Count

		    if (count3 <= 0)
                goto INSN_1810010EC
            endif

		    while ("{il2cpp array field local11->}" == 0xFFFFFFFFFFFFFFFF)

		        Unity.Physics.RigidBody rigidBody = ProjectM.RigidBodyAccessors.CreateRigidBody()
		          = rigidBody.
		        System.Single single = rigidBody.WorldFromBody.pos.z

		        .Add()
		        local17 += 1

		        System.Int32 count4 = chunk.Count
		    endwhile
            
		    goto INSN_1810010D8
            
		endif
        
		return


