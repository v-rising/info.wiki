Type: Snapshot_cfiggjfcfh


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfiggjfcfh
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 16 = 16
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local10, 6) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_182B33741
            endif

		    netBuffer.Write()

		    INSN_182B33741:

		    if (item == 0)
                goto INSN_182B3378D
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_182B3378D:
		endif
        

		if (item == 0)
            goto INSN_182B3380E
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_182B3380E
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_182B3380E:

		if (item == 0)
            goto INSN_182B33880
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_182B33880
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_182B33880:

		if (item == 0)
            goto INSN_182B338C6
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_182B338C6
        endif
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_182B338C6:

		if (item == 0)
            goto INSN_182B33938
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_182B33938
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_182B33938:

		if ( == 0)
            goto INSN_182B339E0
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean2) //(Boolean value)

		netBuffer.Write(boolean2) //(Boolean value)

		if (boolean2 == False)
            goto INSN_182B3399C
        endif
		System.Single teleportBuff_EndCameraRotation = this.TeleportBuff_EndCameraRotation

		netBuffer.Write(teleportBuff_EndCameraRotation) //(Single source)

		INSN_182B3399C:

		if (boolean2 == False)
            goto INSN_182B339D1
        endif

		netBuffer.Write()
		System.Single single = this.TeleportBuff_EndPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.TeleportBuff_EndPosition.z

		netBuffer.Write(single2) //(Single source)

		INSN_182B339D1:
		System.Boolean teleportBuff_SetCameraRotationOnTeleport = this.TeleportBuff_SetCameraRotationOnTeleport

		netBuffer.Write(teleportBuff_SetCameraRotationOnTeleport) //(Boolean value)

		INSN_182B339E0:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfiggjfcfh
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 6 = 6
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 6) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.Buff_Stacks = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_182B332E0
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_182B332E0:

		    if (boolean3 == False)
                goto INSN_182B33311
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_182B33311:
		endif
        

		if (local3 == 0)
            goto INSN_182B33390
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_182B33390
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182B33390:

		if (local3 == 0)
            goto INSN_182B333D4
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_182B333D4
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_182B333D4:

		if (local3 == 0)
            goto INSN_182B33401
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_182B33401
        endif
		ulong local39 = 0
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.ReadRangedInteger(local39, 2) //(Int32 min, Int32 max)
		this.FadeToBlack_Manual_FadeState = int32

		INSN_182B33401:

		if ( == 0)
            goto INSN_182B33471
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_182B33471
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182B33471:

		if ( == 0)
            goto INSN_182B334F1
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_182B334AE
        endif

		System.Single single = netBuffer.ReadFloat()
		this.TeleportBuff_EndCameraRotation = single

		INSN_182B334AE:

		if (boolean9 == False)
            goto INSN_182B334E3
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.TeleportBuff_EndPosition = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.TeleportBuff_EndPosition.y = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.TeleportBuff_EndPosition.z = single4

		INSN_182B334E3:

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		this.TeleportBuff_SetCameraRotationOnTeleport = boolean10

		INSN_182B334F1:
		return


