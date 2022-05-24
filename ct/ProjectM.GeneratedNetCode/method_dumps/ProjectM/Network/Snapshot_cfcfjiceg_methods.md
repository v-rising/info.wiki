Type: Snapshot_cfcfjiceg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfcfjiceg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 16 = 16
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
                goto INSN_184334C0B
            endif

		    netBuffer.Write()

		    INSN_184334C0B:

		    if (item == 0)
                goto INSN_184334C57
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184334C57:
		endif
        

		if (item == 0)
            goto INSN_184334CD2
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184334CD2
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184334CD2:

		if (item == 0)
            goto INSN_184334D43
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184334D43
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184334D43:
		ulong local38 = 0

		if (item == 0)
            goto INSN_184334FB4
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184334FB4
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local38 > lifeTime_Duration)
            goto INSN_184334DA3
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184334F45
        endif

		INSN_184334DA3:
		System.Object[] local42 = new System.Object[4]

		if (local42 == 0)
            goto INSN_184334DF7
        endif

		if (local42 == 0)
            goto INSN_18433537A
        endif

		INSN_184334DF7:
		local42[0] = local42

		if (local42 == 0)
            goto INSN_184334E4A
        endif

		if (local42 == 0)
            goto INSN_18433539A
        endif

		INSN_184334E4A:
		local42[1] = local42

		if (local42 == 0)
            goto INSN_184334E9A
        endif

		if (local42 == 0)
            goto INSN_1843353BA
        endif

		INSN_184334E9A:
		local42[2] = local42

		if (local42 == 0)
            goto INSN_184334EEA
        endif

		if (local42 == 0)
            goto INSN_1843353DA
        endif

		INSN_184334EEA:
		local42[3] = local42

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local42) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184334F45:
		local44 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184334F59
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_184334F5D
        endif

		INSN_184334F59:

		INSN_184334F5D:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184334F70
        endif

		if (local38 <= 10000)
            goto INSN_184334F73
        endif

		INSN_184334F70:
		ulong local51 = 0

		INSN_184334F73:
		ulong local53 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local51, local53, 10000, local54) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184334FB4:

		if ( == 0)
            goto INSN_184335340
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()
		System.Boolean spawnSequenceForEntity_PlayOnSelf = this.SpawnSequenceForEntity_PlayOnSelf

		netBuffer.Write(spawnSequenceForEntity_PlayOnSelf) //(Boolean value)

		if (string == 0)
            goto INSN_184335295
        endif
		System.Single spawnSequenceForEntity_Scale = this.SpawnSequenceForEntity_Scale

		if (local38 > spawnSequenceForEntity_Scale)
            goto INSN_18433507F
        endif

		if (spawnSequenceForEntity_Scale <= 100)
            goto INSN_184335226
        endif

		INSN_18433507F:
		System.Object[] local66 = new System.Object[4]

		if (local66 == 0)
            goto INSN_1843350D3
        endif

		if (local66 == 0)
            goto INSN_1843353FA
        endif

		INSN_1843350D3:
		local66[0] = local66

		if (local66 == 0)
            goto INSN_184335126
        endif

		if (local66 == 0)
            goto INSN_184335420
        endif

		INSN_184335126:
		local66[1] = local66

		if (local66 == 0)
            goto INSN_184335176
        endif

		if (local66 == 0)
            goto INSN_184335440
        endif

		INSN_184335176:
		local66[2] = local66

		if (local66 == 0)
            goto INSN_1843351C6
        endif

		if (local66 == 0)
            goto INSN_184335460
        endif

		INSN_1843351C6:
		local66[3] = local66

		System.String string2 = System.String.Format("Synced Float '(float)SpawnSequenceForEntity_Scale' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local66) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single spawnSequenceForEntity_Scale2 = this.SpawnSequenceForEntity_Scale

		INSN_184335226:
		local68 = spawnSequenceForEntity_Scale2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_18433523A
        endif

		if (spawnSequenceForEntity_Scale2 <= 100)
            goto INSN_18433523E
        endif

		INSN_18433523A:

		INSN_18433523E:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184335251
        endif

		if (local38 <= 100)
            goto INSN_184335254
        endif

		INSN_184335251:
		ulong local75 = 0

		INSN_184335254:
		ulong local77 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local75, local77, 100, local78) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184335295:

		if (string == 0)
            goto INSN_1843352E1
        endif
		ProjectM.Network.NetworkId spawnSequenceForEntity_SecondaryTarget = this.SpawnSequenceForEntity_SecondaryTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_SecondaryTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_1843352E1:

		if (string == 0)
            goto INSN_1843352F4
        endif

		netBuffer.Write()

		INSN_1843352F4:

		if (local66 == 0)
            goto INSN_184335340
        endif
		ProjectM.Network.NetworkId spawnSequenceForEntity_Target = this.SpawnSequenceForEntity_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184335340:
		return
		throw new System.NullReferenceException()

		INSN_18433537A:

		INSN_18433539A:

		INSN_1843353BA:

		INSN_1843353DA:

		INSN_1843353FA:

		INSN_184335420:

		INSN_184335440:

		INSN_184335460:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfcfjiceg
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
                goto INSN_1843346E7
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1843346E7:

		    if (boolean3 == False)
                goto INSN_184334718
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_184334718:
		endif
        

		if (local3 == 0)
            goto INSN_18433478F
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_18433478F
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18433478F:

		if (local3 == 0)
            goto INSN_1843347CE
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_1843347CE
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_1843347CE:

		if (local3 == 0)
            goto INSN_184334826
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184334826
        endif
		ulong local37 = 0
		ulong local38 = 0
		System.Int32 2 = 2

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local38, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_184334826:
		ulong local40 = 0

		if ( == 0)
            goto INSN_184334989
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.SpawnSequenceForEntity_PlayOnSelf = boolean11

		if (boolean7 == False)
            goto INSN_1843348BE
        endif
		ulong local51 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local51, 100, 4) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.SpawnSequenceForEntity_Scale = single2

		INSN_1843348BE:

		if (boolean8 == False)
            goto INSN_18433491A
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpawnSequenceForEntity_SecondaryTarget = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18433491A:

		if (boolean9 == False)
            goto INSN_18433492D
        endif

		System.Int32 int32 = netBuffer.ReadInt32()
		this.SpawnSequenceForEntity_SequenceGuid = int32

		INSN_18433492D:

		if (boolean10 == False)
            goto INSN_184334989
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpawnSequenceForEntity_Target = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184334989:
		return


