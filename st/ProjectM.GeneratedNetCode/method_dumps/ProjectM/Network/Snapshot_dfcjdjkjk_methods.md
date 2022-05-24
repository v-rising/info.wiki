Type: Snapshot_dfcjdjkjk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_dfcjdjkjk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 15 = 15
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 5 = 5

		    [instruction error - managed method being called is null]
		    System.Int32 6 = 6

		    [instruction error - managed method being called is null]
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_183805EE3
            endif

		    netBuffer.Write()

		    INSN_183805EE3:

		    if (item == 0)
                goto INSN_183805F2F
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()
		endif
        

		if (item == 0)
            goto INSN_1838062B1
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_183806217
        endif
		System.Single dash_Range = this.Dash_Range
		ulong local36 = 0

		if (local36 > dash_Range)
            goto INSN_183806003
        endif

		if (dash_Range <= 300)
            goto INSN_1838061AA
        endif

		INSN_183806003:
		System.Object[] local37 = new System.Object[4]

		if (local37 == 0)
            goto INSN_183806057
        endif

		if (local37 == 0)
            goto INSN_183806444
        endif

		INSN_183806057:
		local37[0] = local37

		if (local37 == 0)
            goto INSN_1838060AA
        endif

		if (local37 == 0)
            goto INSN_183806464
        endif

		INSN_1838060AA:
		local37[1] = local37

		if (local37 == 0)
            goto INSN_1838060FA
        endif

		if (local37 == 0)
            goto INSN_183806484
        endif

		INSN_1838060FA:
		local37[2] = local37

		if (local37 == 0)
            goto INSN_18380614A
        endif

		if (local37 == 0)
            goto INSN_1838064A4
        endif

		INSN_18380614A:
		local37[3] = local37

		System.String string = System.String.Format("Synced Float '(float)Dash_Range' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single dash_Range2 = this.Dash_Range

		INSN_1838061AA:
		local39 = dash_Range2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1838061BD
        endif

		if (dash_Range2 <= 300)
            goto INSN_1838061C0
        endif

		INSN_1838061BD:

		INSN_1838061C0:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1838061D4
        endif

		if (local36 <= 300)
            goto INSN_1838061D7
        endif

		INSN_1838061D4:
		ulong local46 = 0

		INSN_1838061D7:
		ulong local48 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local46, local48, 300, local49) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183806217:

		if (item == 0)
            goto INSN_183806237
        endif
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_183806237:

		if (item == 0)
            goto INSN_18380626C
        endif

		netBuffer.Write()
		System.Single single = this.Dash_StartPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Dash_StartPosition.z

		netBuffer.Write(single2) //(Single source)

		INSN_18380626C:

		if (local37 == 0)
            goto INSN_1838062B1
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_1838062B1:
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_183806323
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_183806323:
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183806395
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_183806395:
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183806407
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_183806407:
		return
		throw new System.NullReferenceException()

		INSN_183806444:

		INSN_183806464:

		INSN_183806484:

		INSN_1838064A4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_dfcjdjkjk
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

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
                goto INSN_183805A01
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183805A01:

		    if (boolean3 == False)
                goto INSN_183805A32
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId
		endif
        

		if (local3 == 0)
            goto INSN_183805B4F
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_183805ABB
        endif
		ulong local32 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local32, 300, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Dash_Range = single

		INSN_183805ABB:

		if (boolean5 == False)
            goto INSN_183805AD5
        endif
		ulong local36 = 0
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.ReadRangedInteger(local36, 2) //(Int32 min, Int32 max)
		this.Dash_RotationMode = int32

		INSN_183805AD5:

		if (boolean6 == False)
            goto INSN_183805B0A
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.Dash_StartPosition = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.Dash_StartPosition.y = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.Dash_StartPosition.z = single4

		INSN_183805B0A:

		if (boolean7 == False)
            goto INSN_183805B4F
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.Dash_StartRotation = single5

		System.Single single6 = netBuffer.ReadFloat()
		this. = single6

		System.Single single7 = netBuffer.ReadFloat()
		this. = single7

		System.Single single8 = netBuffer.ReadFloat()
		this. = single8

		INSN_183805B4F:

		if (local3 == 0)
            goto INSN_183805BD2
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_183805BD2
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183805BD2:

		if ( == 0)
            goto INSN_183805C16
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_183805C16
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_183805C16:

		if ( == 0)
            goto INSN_183805C86
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_183805C86
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183805C86:
		return


