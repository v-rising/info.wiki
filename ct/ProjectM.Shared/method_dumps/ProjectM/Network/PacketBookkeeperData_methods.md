Type: PacketBookkeeperData


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	System.Void .ctor(System.Int32 maxUserCount, Unity.Collections.Allocator allocator)
		System.Int32 local3 = allocator.value__
		ulong local4 = 0
		System.Int64 local5 = maxUserCount * 180

		..ctor()
		ulong local7 = 0
		System.Int64 local8 = maxUserCount * 0x8CA0
		this.PacketInfos = local4
		local5 = local8

		..ctor()
		ulong local10 = 0
		this.EntitiesInPacket = local7
		local5 = local8

		..ctor()
		this.MaxUserCount = maxUserCount
		this.DestroyedInPacket = local10
		this.Frame = 4294967295
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	System.Void Dispose()
		throw new System.MissingMethodException()
		throw new System.MissingMethodException()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	System.Void BeginFrame(System.Int32 frame)
		this.Frame = frame
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	System.Int32 GetIndexInPacketInfos(ProjectM.Network.PacketId packetId)
		 += packetId
		System.UInt64 local3 = (System.UInt64) packetId / 180
		local3 += local3
		System.Int64 local4 = local3 * 180
		packetId -= local4
		System.Int32 local5 = packetId.UserIndex
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	ProjectM.Network.PacketInfo GetPacketInfo(ProjectM.Network.PacketId packetId)
		 += packetId
		System.UInt64 local3 = (System.UInt64) packetId / 180
		local3 += local3
		System.Int64 local4 = local3 * 180
		packetId -= local4
		System.Int32 local5 = packetId.UserIndex
		local3 += packetId
		//UNKNOWN CLASS OFFSET READ HERE
		return constant3



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	Unity.Collections.NativeSlice`1<ProjectM.Network.NetworkId> GetEntitiesInPacket(ProjectM.Network.PacketId packetId)
		 += il2cppMethodInfo
		System.UInt64 local3 = (System.UInt64) il2cppMethodInfo / 180
		local3 += local3
		System.Int64 local4 = local3 * 180
		il2cppMethodInfo -= local4
		local3 += il2cppMethodInfo
		//UNKNOWN CLASS OFFSET READ HERE
		System.Boolean local5 =  != 0

		Unity.Assertions.Assert.IsTrue(local5) //(Boolean condition)
		  = packetId.
		ulong local7 = 0
		  = packetId.
		this.PacketInfos = local7
		this. = local7
		 += il2cppMethodInfo
		System.UInt64 local9 = (System.UInt64) il2cppMethodInfo / 180
		local9 += local9
		System.Int64 local10 = local9 * 180
		il2cppMethodInfo -= local10
		  = il2cppMethodInfo * local5
		il2cppMethodInfo += il2cppMethodInfo
		System.Int64 local12 = il2cppMethodInfo * 200

		this..ctor()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	Unity.Collections.NativeSlice`1<Unity.Entities.Entity> GetDestroyedInPacket(ProjectM.Network.PacketId packetId)
		 += il2cppMethodInfo
		System.UInt64 local3 = (System.UInt64) il2cppMethodInfo / 180
		local3 += local3
		System.Int64 local4 = local3 * 180
		il2cppMethodInfo -= local4
		local3 += il2cppMethodInfo
		//UNKNOWN CLASS OFFSET READ HERE
		System.Boolean local5 =  != 0

		Unity.Assertions.Assert.IsTrue(local5) //(Boolean condition)
		  = packetId.
		ulong local7 = 0
		  = packetId.
		this.PacketInfos = local7
		this. = local7
		 += il2cppMethodInfo
		System.UInt64 local9 = (System.UInt64) il2cppMethodInfo / 180
		local9 += local9
		System.Int64 local10 = local9 * 180
		il2cppMethodInfo -= local10
		  = il2cppMethodInfo * local5
		il2cppMethodInfo += il2cppMethodInfo
		System.Int64 local12 = il2cppMethodInfo * 200

		this..ctor()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	System.Boolean TryGetPacketContentAndConfirm(ProjectM.Network.PacketId packetId, Unity.Collections.NativeSlice`1<ProjectM.Network.NetworkId>& entitiesInPacket, Unity.Collections.NativeSlice`1<Unity.Entities.Entity>& destroyedInPacket)
		ulong local4 = 0
		entitiesInPacket.m_Buffer = local4
		entitiesInPacket. = local4
		destroyedInPacket.m_Buffer = local4
		destroyedInPacket. = local4

		System.Boolean isPacketIdWithinSavedRange = this.IsPacketIdWithinSavedRange(packetId) //(PacketId packetId)

		if (isPacketIdWithinSavedRange != False)
		    System.Int32 maxUserCount = this.MaxUserCount
		     += packetId
		    System.UInt64 local9 = (System.UInt64) packetId / 180
		    local9 += local9
		    System.Int64 local10 = local9 * 180
		    packetId -= local10
		    ProjectM.Network.PacketId local11 = packetId * maxUserCount
		    System.Int32 local12 = local11.UserIndex

		    if ( != 0)

		        if ( != 2)
		            Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> entitiesInPacket = this.EntitiesInPacket
		            ulong local14 = 0
		             += packetId
		            System.UInt64 local16 = (System.UInt64) packetId / 180
		            local16 += local16
		            System.Int64 local17 = local16 * 180
		            packetId -= local17
		            ProjectM.Network.PacketId local18 = packetId * maxUserCount
		            local18 += packetId
		            System.Int64 local20 = local18 * 200

		            ..ctor(entitiesInPacket, local20, local17) //(NativeArray`1 array, Int32 start, Int32 length)
		            ulong local21 = 0
		            entitiesInPacket.m_Buffer = local14
		            Unity.Collections.NativeArray`1<Unity.Entities.Entity> destroyedInPacket = this.DestroyedInPacket

		            ..ctor(destroyedInPacket, local20, local17) //(NativeArray`1 array, Int32 start, Int32 length)
		            destroyedInPacket.m_Buffer = local21
		        else

		            System.String string = System.String.Format("TryGetPacketContentAndConfirm: {0} is invalid for user: {1}", packetId, packetId) //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        ulong local29 = 0
		    endif
            
		    return local29



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	System.Boolean IsPacketIdWithinSavedRange(ProjectM.Network.PacketId packetId)
		System.Int32 frame = this.Frame

		if (packetId > "IsPacketIdWithinSavedRange: currentFrame is below 0.")
		    return True

		    UnityEngine.Debug.LogError("IsPacketIdWithinSavedRange: currentFrame is below 0.") //(Object message)
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	System.Int32 GetEntityStartIndex(System.Int32 frame, System.Int32 userIndex)
		 += frame
		System.UInt64 local4 = (System.UInt64) frame / 180
		local4 += local4
		System.Int64 local5 = local4 * 180
		frame -= local5
		frame += userIndex
		System.Int64 local6 = frame * 200
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	System.Int32 GetDestroyStartIndex(System.Int32 frame, System.Int32 userIndex)
		 += frame
		System.UInt64 local4 = (System.UInt64) frame / 180
		local4 += local4
		System.Int64 local5 = local4 * 180
		frame -= local5
		frame += userIndex
		System.Int64 local6 = frame * 200
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PacketBookkeeperData
	System.Void ClearForUser(System.Int32 userIndex)
		ulong local2 = 0
		local2 += 1
		 += userIndex
		System.UInt64 local4 = (System.UInt64) userIndex / 180
		local4 += local4
		System.Int64 local5 = local4 * 180
		userIndex -= local5
		local4 += userIndex
		return


