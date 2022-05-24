Type: Snapshot_adbbickeikd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbbickeikd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local11, 2) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (item != 0)

		    netBuffer.Write()
		    System.Boolean castleRoom_IsMissingWalls = this.CastleRoom_IsMissingWalls

		    netBuffer.Write(castleRoom_IsMissingWalls) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_183780818
        endif
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_183780818
        endif

		netBuffer.Write()
		System.Single single = this.Translation_Value.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Translation_Value.z

		netBuffer.Write(single2) //(Single source)

		INSN_183780818:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbbickeikd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 2) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()
		    this.CastleRoom_HasRoof = boolean

		    System.Boolean boolean2 = netBuffer.ReadBoolean()
		    this.CastleRoom_IsMissingWalls = boolean2
		endif
        

		if (local3 == 0)
            goto INSN_18378066A
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_18378066A
        endif

		System.Single single = netBuffer.ReadFloat()
		this.Translation_Value = single

		System.Single single2 = netBuffer.ReadFloat()
		this.Translation_Value.y = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.Translation_Value.z = single3

		INSN_18378066A:
		return


