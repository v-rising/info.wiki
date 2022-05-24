Type: Snapshot_djigibich


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_djigibich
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

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 7) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 6 = 6

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_183806B91
            endif

		    netBuffer.Write()

		    INSN_183806B91:

		    if (item == 0)
                goto INSN_183806BDD
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_183806BDD:
		endif
        

		if (item == 0)
            goto INSN_183806C60
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_183806C60
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_183806C60:

		if (item == 0)
            goto INSN_183806CD1
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183806CD1
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_183806CD1:

		if (item == 0)
            goto INSN_183806F50
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_183806F50
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration
		ulong local43 = 0

		if (local43 > lifeTime_Duration)
            goto INSN_183806D41
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_183806EE3
        endif

		INSN_183806D41:
		System.Object[] local44 = new System.Object[4]

		if (local44 == 0)
            goto INSN_183806D95
        endif

		if (local44 == 0)
            goto INSN_18380712E
        endif

		INSN_183806D95:
		local44[0] = local44

		if (local44 == 0)
            goto INSN_183806DE8
        endif

		if (local44 == 0)
            goto INSN_18380714E
        endif

		INSN_183806DE8:
		local44[1] = local44

		if (local44 == 0)
            goto INSN_183806E38
        endif

		if (local44 == 0)
            goto INSN_18380716E
        endif

		INSN_183806E38:
		local44[2] = local44

		if (local44 == 0)
            goto INSN_183806E88
        endif

		if (local44 == 0)
            goto INSN_18380718E
        endif

		INSN_183806E88:
		local44[3] = local44

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_183806EE3:
		local46 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_183806EF6
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_183806EF9
        endif

		INSN_183806EF6:

		INSN_183806EF9:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_183806F0D
        endif

		if (local43 <= 10000)
            goto INSN_183806F10
        endif

		INSN_183806F0D:
		ulong local53 = 0

		INSN_183806F10:
		ulong local55 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local53, local55, 10000, local56) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183806F50:

		if ( == 0)
            goto INSN_183807017
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string == 0)
            goto INSN_183806FD2
        endif

		netBuffer.Write()
		System.Single single = this.SpawnSleepingBuff_Position.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.SpawnSleepingBuff_Position.z

		netBuffer.Write(single2) //(Single source)

		INSN_183806FD2:

		if (string == 0)
            goto INSN_183807017
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_183807017:

		if ( == 0)
            goto INSN_183807089
        endif
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_183807089
        endif
		ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_183807089:

		if ( == 0)
            goto INSN_1838070FB
        endif
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_1838070FB
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_1838070FB:
		return
		throw new System.NullReferenceException()

		INSN_18380712E:

		INSN_18380714E:

		INSN_18380716E:

		INSN_18380718E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_djigibich
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 7 = 7
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 7) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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
		System.Int32 6 = 6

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
                goto INSN_183806662
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_183806662:

		    if (boolean3 == False)
                goto INSN_183806693
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_183806693:
		endif
        

		if (local3 == 0)
            goto INSN_183806712
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_183806712
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183806712:

		if (local3 == 0)
            goto INSN_183806759
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_183806759
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_183806759:

		if (local3 == 0)
            goto INSN_1838067B7
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_1838067B7
        endif
		ulong local39 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local39, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_1838067B7:

		if ( == 0)
            goto INSN_183806855
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_183806810
        endif

		System.Single single2 = netBuffer.ReadFloat()
		this.SpawnSleepingBuff_Position = single2

		System.Single single3 = netBuffer.ReadFloat()
		this.SpawnSleepingBuff_Position.y = single3

		System.Single single4 = netBuffer.ReadFloat()
		this.SpawnSleepingBuff_Position.z = single4

		INSN_183806810:

		if (boolean8 == False)
            goto INSN_183806855
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.SpawnSleepingBuff_Rotation = single5

		System.Single single6 = netBuffer.ReadFloat()
		this. = single6

		System.Single single7 = netBuffer.ReadFloat()
		this. = single7

		System.Single single8 = netBuffer.ReadFloat()
		this. = single8

		INSN_183806855:

		if ( == 0)
            goto INSN_183806896
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		if (boolean9 == False)
            goto INSN_183806896
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpellTarget_Target = networkId4

		INSN_183806896:

		if ( == 0)
            goto INSN_183806906
        endif

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		if (boolean10 == False)
            goto INSN_183806906
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183806906:
		return


