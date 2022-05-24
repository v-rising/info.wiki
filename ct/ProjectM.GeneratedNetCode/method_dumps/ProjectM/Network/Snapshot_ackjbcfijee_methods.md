Type: Snapshot_ackjbcfijee


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackjbcfijee
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 4) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 4 = 4

		    [instruction error - managed method being called is null]
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184F3AB20
            endif

		    netBuffer.Write()

		    INSN_184F3AB20:

		    if (item == 0)
                goto INSN_184F3AB6C
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()
		endif
        

		if (item == 0)
            goto INSN_184F3AEEE
        endif
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_184F3AE54
        endif
		System.Single dash_Range = this.Dash_Range
		ulong local35 = 0

		if (local35 > dash_Range)
            goto INSN_184F3AC40
        endif

		if (dash_Range <= 300)
            goto INSN_184F3ADE7
        endif

		INSN_184F3AC40:
		System.Object[] local36 = new System.Object[4]

		if (local36 == 0)
            goto INSN_184F3AC94
        endif

		if (local36 == 0)
            goto INSN_184F3B00F
        endif

		INSN_184F3AC94:
		local36[0] = local36

		if (local36 == 0)
            goto INSN_184F3ACE7
        endif

		if (local36 == 0)
            goto INSN_184F3B02F
        endif

		INSN_184F3ACE7:
		local36[1] = local36

		if (local36 == 0)
            goto INSN_184F3AD37
        endif

		if (local36 == 0)
            goto INSN_184F3B04F
        endif

		INSN_184F3AD37:
		local36[2] = local36

		if (local36 == 0)
            goto INSN_184F3AD87
        endif

		if (local36 == 0)
            goto INSN_184F3B06F
        endif

		INSN_184F3AD87:
		local36[3] = local36

		System.String string = System.String.Format("Synced Float '(float)Dash_Range' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local36) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single dash_Range2 = this.Dash_Range

		INSN_184F3ADE7:
		local38 = dash_Range2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184F3ADFA
        endif

		if (dash_Range2 <= 300)
            goto INSN_184F3ADFD
        endif

		INSN_184F3ADFA:

		INSN_184F3ADFD:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184F3AE11
        endif

		if (local35 <= 300)
            goto INSN_184F3AE14
        endif

		INSN_184F3AE11:
		ulong local45 = 0

		INSN_184F3AE14:
		ulong local47 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local45, local47, 300, local48) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F3AE54:

		if (item == 0)
            goto INSN_184F3AE74
        endif
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184F3AE74:

		if (item == 0)
            goto INSN_184F3AEA9
        endif

		netBuffer.Write()
		System.Single single = this.Dash_StartPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Dash_StartPosition.z

		netBuffer.Write(single2) //(Single source)

		INSN_184F3AEA9:

		if (local36 == 0)
            goto INSN_184F3AEEE
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_184F3AEEE:
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_184F3AF60
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184F3AF60:
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184F3AFD2
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184F3AFD2:
		return
		throw new System.NullReferenceException()

		INSN_184F3B00F:

		INSN_184F3B02F:

		INSN_184F3B04F:

		INSN_184F3B06F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ackjbcfijee
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 4) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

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
                goto INSN_184F3A6C3
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184F3A6C3:

		    if (boolean3 == False)
                goto INSN_184F3A6F4
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId
		endif
        

		if (local3 == 0)
            goto INSN_184F3A810
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184F3A77C
        endif
		ulong local31 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local31, 300, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Dash_Range = single

		INSN_184F3A77C:

		if (boolean5 == False)
            goto INSN_184F3A796
        endif
		ulong local35 = 0
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.ReadRangedInteger(local35, 2) //(Int32 min, Int32 max)
		this.Dash_RotationMode = int32

		INSN_184F3A796:

		if (boolean6 == False)
            goto INSN_184F3A7CB
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.Dash_StartPosition = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.Dash_StartPosition.y = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.Dash_StartPosition.z = single4

		INSN_184F3A7CB:

		if (boolean7 == False)
            goto INSN_184F3A810
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.Dash_StartRotation = single5

		System.Single single6 = netBuffer.ReadFloat()
		this. = single6

		System.Single single7 = netBuffer.ReadFloat()
		this. = single7

		System.Single single8 = netBuffer.ReadFloat()
		this. = single8

		INSN_184F3A810:

		if (local3 == 0)
            goto INSN_184F3A890
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184F3A890
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F3A890:

		if ( == 0)
            goto INSN_184F3A8E3
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_184F3A8E3
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_184F3A8E3:
		return


