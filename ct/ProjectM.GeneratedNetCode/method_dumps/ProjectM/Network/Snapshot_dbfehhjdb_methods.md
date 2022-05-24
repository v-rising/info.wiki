Type: Snapshot_dbfehhjdb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_dbfehhjdb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 17 = 17
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 6) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
                goto INSN_184F2E5B6
            endif

		    netBuffer.Write()

		    INSN_184F2E5B6:

		    if (item == 0)
                goto INSN_184F2E602
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()
		endif
        

		if (item == 0)
            goto INSN_184F2E984
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_184F2E8EA
        endif
		System.Single dash_Range = this.Dash_Range
		ulong local37 = 0

		if (local37 > dash_Range)
            goto INSN_184F2E6D6
        endif

		if (dash_Range <= 300)
            goto INSN_184F2E87D
        endif

		INSN_184F2E6D6:
		System.Object[] local38 = new System.Object[4]

		if (local38 == 0)
            goto INSN_184F2E72A
        endif

		if (local38 == 0)
            goto INSN_184F2EB89
        endif

		INSN_184F2E72A:
		local38[0] = local38

		if (local38 == 0)
            goto INSN_184F2E77D
        endif

		if (local38 == 0)
            goto INSN_184F2EBA9
        endif

		INSN_184F2E77D:
		local38[1] = local38

		if (local38 == 0)
            goto INSN_184F2E7CD
        endif

		if (local38 == 0)
            goto INSN_184F2EBC9
        endif

		INSN_184F2E7CD:
		local38[2] = local38

		if (local38 == 0)
            goto INSN_184F2E81D
        endif

		if (local38 == 0)
            goto INSN_184F2EBE9
        endif

		INSN_184F2E81D:
		local38[3] = local38

		System.String string = System.String.Format("Synced Float '(float)Dash_Range' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local38) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single dash_Range2 = this.Dash_Range

		INSN_184F2E87D:
		local40 = dash_Range2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184F2E890
        endif

		if (dash_Range2 <= 300)
            goto INSN_184F2E893
        endif

		INSN_184F2E890:

		INSN_184F2E893:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184F2E8A7
        endif

		if (local37 <= 300)
            goto INSN_184F2E8AA
        endif

		INSN_184F2E8A7:
		ulong local47 = 0

		INSN_184F2E8AA:
		ulong local49 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local47, local49, 300, local50) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F2E8EA:

		if (item == 0)
            goto INSN_184F2E90A
        endif
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184F2E90A:

		if (item == 0)
            goto INSN_184F2E93F
        endif

		netBuffer.Write()
		System.Single single = this.Dash_StartPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Dash_StartPosition.z

		netBuffer.Write(single2) //(Single source)

		INSN_184F2E93F:

		if (local38 == 0)
            goto INSN_184F2E984
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_184F2E984:
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_184F2E9F6
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184F2E9F6:
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184F2EA68
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184F2EA68:
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184F2EADA
        endif
		ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184F2EADA:
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184F2EB4C
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_184F2EB4C:
		return
		throw new System.NullReferenceException()

		INSN_184F2EB89:

		INSN_184F2EBA9:

		INSN_184F2EBC9:

		INSN_184F2EBE9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_dbfehhjdb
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
                goto INSN_184F2E086
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184F2E086:

		    if (boolean3 == False)
                goto INSN_184F2E0B7
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId
		endif
        

		if (local3 == 0)
            goto INSN_184F2E1D4
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184F2E140
        endif
		ulong local33 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local33, 300, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Dash_Range = single

		INSN_184F2E140:

		if (boolean5 == False)
            goto INSN_184F2E15A
        endif
		ulong local37 = 0
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.ReadRangedInteger(local37, 2) //(Int32 min, Int32 max)
		this.Dash_RotationMode = int32

		INSN_184F2E15A:

		if (boolean6 == False)
            goto INSN_184F2E18F
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.Dash_StartPosition = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.Dash_StartPosition.y = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.Dash_StartPosition.z = single4

		INSN_184F2E18F:

		if (boolean7 == False)
            goto INSN_184F2E1D4
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.Dash_StartRotation = single5

		System.Single single6 = netBuffer.ReadFloat()
		this. = single6

		System.Single single7 = netBuffer.ReadFloat()
		this. = single7

		System.Single single8 = netBuffer.ReadFloat()
		this. = single8

		INSN_184F2E1D4:

		if (local3 == 0)
            goto INSN_184F2E257
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184F2E257
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F2E257:

		if ( == 0)
            goto INSN_184F2E29B
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_184F2E29B
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_184F2E29B:

		if ( == 0)
            goto INSN_184F2E2DC
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_184F2E2DC
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpellTarget_Target = networkId4

		INSN_184F2E2DC:

		if ( == 0)
            goto INSN_184F2E34C
        endif

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		if (boolean11 == False)
            goto INSN_184F2E34C
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F2E34C:
		return


