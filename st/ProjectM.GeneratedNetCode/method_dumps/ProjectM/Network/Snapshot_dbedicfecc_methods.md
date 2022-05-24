Type: Snapshot_dbedicfecc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_dbedicfecc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 14 = 14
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

		    netBuffer.Write()

		    if (item != 0)

		        ProjectM.Network.NetworkSync.WriteNetworkId()

		        .set_Item()
		    endif
            

		    if (item == 0)
                goto INSN_1837726EA
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_1837726EA
            endif
		    System.Single lifeTime_Duration = this.LifeTime_Duration
		    ulong local24 = 0

		    if (local24 > lifeTime_Duration)
                goto INSN_1837724DB
            endif

		    if (lifeTime_Duration <= 10000)
                goto INSN_18377267D
            endif

		    INSN_1837724DB:
		    System.Object[] local25 = new System.Object[4]

		    if (local25 == 0)
                goto INSN_18377252F
            endif

		    if (local25 == 0)
                goto INSN_183772918
            endif

		    INSN_18377252F:
		    local25[0] = local25

		    if (local25 == 0)
                goto INSN_183772582
            endif

		    if (local25 == 0)
                goto INSN_183772938
            endif

		    INSN_183772582:
		    local25[1] = local25

		    if (local25 == 0)
                goto INSN_1837725D2
            endif

		    if (local25 == 0)
                goto INSN_183772958
            endif

		    INSN_1837725D2:
		    local25[2] = local25

		    if (local25 == 0)
                goto INSN_183772622
            endif

		    if (local25 == 0)
                goto INSN_183772978
            endif

		    INSN_183772622:
		    local25[3] = local25

		    System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local25) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single lifeTime_Duration2 = this.LifeTime_Duration

		    INSN_18377267D:
		    local27 = lifeTime_Duration2

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_183772690
            endif

		    if (lifeTime_Duration2 <= 10000)
                goto INSN_183772693
            endif

		    INSN_183772690:

		    INSN_183772693:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1837726A7
            endif

		    if (local24 <= 10000)
                goto INSN_1837726AA
            endif

		    INSN_1837726A7:
		    ulong local34 = 0

		    INSN_1837726AA:
		    ulong local36 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local34, local36, 10000, local37) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1837726EA:

		    if (item == 0)
                goto INSN_183772754
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_183772754
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_183772754:

		    if (item == 0)
                goto INSN_1837727C5
            endif
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_1837727C5
            endif
		    ProjectM.Network.NetworkId spellTarget_Target = this.SpellTarget_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spellTarget_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_1837727C5:
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (string == 0)
                goto INSN_183772837
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183772837:
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean) //(Boolean value)

		    if (boolean == False)
                goto INSN_183772880
            endif

		    System.Int32 int32 = netBuffer.WriteRangedInteger()

		    INSN_183772880:
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]

		    netBuffer.Write(int32) //(Boolean value)

		    if (int32 == 0)
                goto INSN_1837728DB
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_1837728DB:
		    return
		    throw new System.NullReferenceException()

		    INSN_183772918:

		    INSN_183772938:

		    INSN_183772958:

		    INSN_183772978:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_dbedicfecc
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

		    if (boolean != False)

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        this.EntityOwner_Owner = networkId
		    endif
            

		    if (local3 == 0)
                goto INSN_183772099
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_183772099
            endif
		    ulong local20 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local20, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.LifeTime_Duration = single

		    INSN_183772099:

		    if (local3 == 0)
                goto INSN_1837720EC
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean3 == False)
                goto INSN_1837720EC
            endif

		    System.Single single2 = netBuffer.ReadFloat()
		    this.Rotation_Value = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    System.Single single5 = netBuffer.ReadFloat()
		    this. = single5

		    INSN_1837720EC:

		    if (local3 == 0)
                goto INSN_18377212B
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean4 == False)
                goto INSN_18377212B
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpellTarget_Target = networkId2

		    INSN_18377212B:

		    if (local3 == 0)
                goto INSN_183772199
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_183772199
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183772199:

		    if ( == 0)
                goto INSN_1837721C8
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_1837721C8
            endif
		    ulong local47 = 0

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local47, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int32

		    INSN_1837721C8:

		    if ( == 0)
                goto INSN_18377220D
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    if (boolean7 == False)
                goto INSN_18377220D
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Translation_Value = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single8

		    INSN_18377220D:
		    return


