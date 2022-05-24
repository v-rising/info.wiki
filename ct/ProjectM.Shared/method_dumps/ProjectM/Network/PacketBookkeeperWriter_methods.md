Type: PacketBookkeeperWriter


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperWriter
	ProjectM.Network.PacketId get_PacketId()
		ProjectM.Network.PacketId PacketId = this.<PacketId>k__BackingField
		return PacketId



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperWriter
	System.Void set_PacketId(ProjectM.Network.PacketId value)
		this.<PacketId>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperWriter
	System.Void .ctor(System.Int32 userIndex, ProjectM.Network.PacketBookkeeperData data)
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> entitiesInPacket = data.EntitiesInPacket
		this.Data = constant1
		this.HasBegun = False
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> destroyedInPacket = data.DestroyedInPacket
		this. = entitiesInPacket
		this. = destroyedInPacket
		this.<PacketId>k__BackingField = userIndex
		ulong local6 = 0
		this.EntityCount = local6
		 += constant3
		System.UInt64 local8 = (System.UInt64) constant3 / 180
		local8 += local8
		System.Int64 local9 = local8 * 180
		 -= local9
		 += userIndex
		System.Int64 local11 = constant3 * 200
		this.EntityStart = local11
		 += constant7
		System.UInt64 local12 = (System.UInt64) constant7 / 180
		local12 += local12
		System.Int64 local13 = local12 * 180
		 -= local13
		 += userIndex
		System.Int64 local14 = constant7 * 200
		this.DestroyedStart = local14
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperWriter
	System.Void BeginPacket()
		ProjectM.Network.PacketId PacketId = this.<PacketId>k__BackingField

		System.Boolean isPacketIdWithinSavedRange = this.IsPacketIdWithinSavedRange(PacketId) //(PacketId packetId)

		Unity.Assertions.Assert.IsTrue(isPacketIdWithinSavedRange) //(Boolean condition)
		ProjectM.Network.PacketId PacketId2 = this.<PacketId>k__BackingField
		 += PacketId2
		System.UInt64 local7 = (System.UInt64) PacketId2 / 180
		local7 += local7
		System.Int64 local8 = local7 * 180
		PacketId2 -= local8
		System.Int32 local9 = PacketId2.UserIndex
		local7 += PacketId2
		this.HasBegun = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperWriter
	System.Void AddEntity(ProjectM.Network.NetworkId networkId)
		System.Int32 entityCount = this.EntityCount

		if (entityCount < 200)
		    System.Int32 entityStart = this.EntityStart
		    entityStart += entityCount
		    entityCount = entityStart
		      = this.
		    entityStart.m_value = networkId
		    return
		endif
        

		UnityEngine.Debug.LogError("Added more entities to a packet that allowed.") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperWriter
	System.Void AddDestroyed(Unity.Entities.Entity entity)
		System.Int32 destroyCount = this.DestroyCount

		if (destroyCount < 200)
		    System.Int32 destroyedStart = this.DestroyedStart
		    destroyedStart += destroyCount
		    destroyCount = destroyedStart
		      = this.
		    destroyedStart.m_value = entity
		    return
		endif
        

		UnityEngine.Debug.LogError("Added more destroyed entities to a packet that allowed.") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperWriter
	System.Boolean EntityInPacket(ProjectM.Network.NetworkId networkId)
		System.Int32 entityStart = this.EntityStart
		System.Int32 entityCount = this.EntityCount
		entityCount += entityStart

		if (entityStart < entityCount)
		      = this.

		    if ( == networkId)

		        if ( == networkId)
                    goto INSN_1838720DF
                endif
		    endif
            
		    entityStart += 1
		endwhile
        
		goto INSN_1838720A6
        
		ulong local4 = 0
		return local4

		INSN_1838720DF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperWriter
	System.Void FinalizePacket()
		System.Boolean hasBegun = this.HasBegun

		Unity.Assertions.Assert.IsTrue(hasBegun) //(Boolean condition)
		ProjectM.Network.PacketId PacketId = this.<PacketId>k__BackingField
		ProjectM.Network.PacketId PacketId2 = this.<PacketId>k__BackingField
		System.Int32 entityCount = this.EntityCount
		System.Int32 destroyCount = this.DestroyCount
		 += PacketId2
		System.UInt64 local9 = (System.UInt64) PacketId2 / 180
		local9 += local9
		System.Int64 local10 = local9 * 180
		PacketId2 -= local10
		System.Int32 local11 = PacketId2.UserIndex
		local9 += PacketId2
		return


