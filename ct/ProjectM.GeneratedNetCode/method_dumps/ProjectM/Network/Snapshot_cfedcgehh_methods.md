Type: Snapshot_cfedcgehh


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfedcgehh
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
                goto INSN_184335AD3
            endif

		    netBuffer.Write()

		    INSN_184335AD3:

		    if (item == 0)
                goto INSN_184335B1F
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()
		endif
        
		ulong local27 = 0

		if (item == 0)
            goto INSN_184335E9B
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
            goto INSN_184335E01
        endif
		System.Single dash_Range = this.Dash_Range

		if (local27 > dash_Range)
            goto INSN_184335BEB
        endif

		if (dash_Range <= 300)
            goto INSN_184335D92
        endif

		INSN_184335BEB:
		System.Object[] local37 = new System.Object[4]

		if (local37 == 0)
            goto INSN_184335C3F
        endif

		if (local37 == 0)
            goto INSN_18433621A
        endif

		INSN_184335C3F:
		local37[0] = local37

		if (local37 == 0)
            goto INSN_184335C92
        endif

		if (local37 == 0)
            goto INSN_18433623A
        endif

		INSN_184335C92:
		local37[1] = local37

		if (local37 == 0)
            goto INSN_184335CE2
        endif

		if (local37 == 0)
            goto INSN_18433625A
        endif

		INSN_184335CE2:
		local37[2] = local37

		if (local37 == 0)
            goto INSN_184335D32
        endif

		if (local37 == 0)
            goto INSN_18433627A
        endif

		INSN_184335D32:
		local37[3] = local37

		System.String string = System.String.Format("Synced Float '(float)Dash_Range' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local37) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single dash_Range2 = this.Dash_Range

		INSN_184335D92:
		local39 = dash_Range2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184335DA6
        endif

		if (dash_Range2 <= 300)
            goto INSN_184335DAA
        endif

		INSN_184335DA6:

		INSN_184335DAA:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184335DBD
        endif

		if (local27 <= 300)
            goto INSN_184335DC0
        endif

		INSN_184335DBD:
		ulong local46 = 0

		INSN_184335DC0:
		ulong local48 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local46, local48, 300, local49) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184335E01:

		if (item == 0)
            goto INSN_184335E21
        endif
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184335E21:

		if (item == 0)
            goto INSN_184335E56
        endif

		netBuffer.Write()
		System.Single single = this.Dash_StartPosition.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Dash_StartPosition.z

		netBuffer.Write(single2) //(Single source)

		INSN_184335E56:

		if (local37 == 0)
            goto INSN_184335E9B
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_184335E9B:

		if ( == 0)
            goto INSN_184335F0D
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(int32) //(Boolean value)

		if (int32 == 0)
            goto INSN_184335F0D
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184335F0D:

		if ( == 0)
            goto INSN_184335F7F
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184335F7F
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184335F7F:

		if ( == 0)
            goto INSN_1843361E0
        endif
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_1843361E0
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local27 > lifeTime_Duration)
            goto INSN_184335FCF
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184336171
        endif

		INSN_184335FCF:
		System.Object[] local79 = new System.Object[4]

		if (local79 == 0)
            goto INSN_184336023
        endif

		if (local79 == 0)
            goto INSN_18433629A
        endif

		INSN_184336023:
		local79[0] = local79

		if (local79 == 0)
            goto INSN_184336076
        endif

		if (local79 == 0)
            goto INSN_1843362C0
        endif

		INSN_184336076:
		local79[1] = local79

		if (local79 == 0)
            goto INSN_1843360C6
        endif

		if (local79 == 0)
            goto INSN_1843362E0
        endif

		INSN_1843360C6:
		local79[2] = local79

		if (local79 == 0)
            goto INSN_184336116
        endif

		if (local79 == 0)
            goto INSN_184336300
        endif

		INSN_184336116:
		local79[3] = local79

		System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local79) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184336171:
		local81 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184336185
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_184336189
        endif

		INSN_184336185:

		INSN_184336189:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_18433619C
        endif

		if (local27 <= 10000)
            goto INSN_18433619F
        endif

		INSN_18433619C:
		ulong local88 = 0

		INSN_18433619F:
		ulong local90 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local88, local90, 10000, local91) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1843361E0:
		return
		throw new System.NullReferenceException()

		INSN_18433621A:

		INSN_18433623A:

		INSN_18433625A:

		INSN_18433627A:

		INSN_18433629A:

		INSN_1843362C0:

		INSN_1843362E0:

		INSN_184336300:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfedcgehh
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
                goto INSN_1843355E9
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1843355E9:

		    if (boolean3 == False)
                goto INSN_18433561A
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId
		endif
        

		if (local3 == 0)
            goto INSN_184335736
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_1843356A2
        endif
		ulong local32 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local32, 300, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Dash_Range = single

		INSN_1843356A2:

		if (boolean5 == False)
            goto INSN_1843356BC
        endif
		ulong local36 = 0
		System.Int32 2 = 2

		System.Int32 int32 = netBuffer.ReadRangedInteger(local36, 2) //(Int32 min, Int32 max)
		this.Dash_RotationMode = int32

		INSN_1843356BC:

		if (boolean6 == False)
            goto INSN_1843356F1
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.Dash_StartPosition = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.Dash_StartPosition.y = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.Dash_StartPosition.z = single4

		INSN_1843356F1:

		if (boolean7 == False)
            goto INSN_184335736
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.Dash_StartRotation = single5

		System.Single single6 = netBuffer.ReadFloat()
		this. = single6

		System.Single single7 = netBuffer.ReadFloat()
		this. = single7

		System.Single single8 = netBuffer.ReadFloat()
		this. = single8

		INSN_184335736:

		if (local3 == 0)
            goto INSN_1843357B6
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_1843357B6
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1843357B6:

		if ( == 0)
            goto INSN_18433580F
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_18433580F
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_18433580F:

		if ( == 0)
            goto INSN_18433586A
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_18433586A
        endif
		ulong local65 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local65, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single9

		INSN_18433586A:
		return


