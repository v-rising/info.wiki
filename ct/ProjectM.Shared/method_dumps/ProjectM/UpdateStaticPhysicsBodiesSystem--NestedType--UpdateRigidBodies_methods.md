Type: UpdateRigidBodies


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateStaticPhysicsBodiesSystem/UpdateRigidBodies
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.RigidBodyAccessors/ChunkData chunkData = ProjectM.RigidBodyAccessors.GetChunkData()
		ulong local8 = 0
		System.Int32 m_Length = chunkData.ChunkColliders.m_Length
		System.Int32 m_Length2 = chunkData.ChunkLocalToWorlds.m_Length
		System.Int32 m_Length3 = chunkData.ChunkPositions.m_Length
		System.Int32 m_Length4 = chunkData.ChunkRotations.m_Length
		System.Int32 m_Length5 = chunkData.ChunkEntities.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Physics.RigidBody rigidBody = ProjectM.RigidBodyAccessors.CreateRigidBody()
		      = rigidBody.
		    System.Single single = rigidBody.WorldFromBody.pos.z

		    .Add()
		    local8 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return


