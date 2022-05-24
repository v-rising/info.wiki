Type: Snapshot_ceecjebgfd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ceecjebgfd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 12 = 12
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
                goto INSN_182B2C917
            endif

		    netBuffer.Write()

		    INSN_182B2C917:

		    if (item == 0)
                goto INSN_182B2C963
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_182B2C963:
		endif
        
		ulong local27 = 0

		if (item == 0)
            goto INSN_182B2CBE1
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_182B2CBE1
        endif
		System.Single deathPvPTimer_ExtraTime_FirstStack = this.DeathPvPTimer_ExtraTime_FirstStack

		if (local27 > deathPvPTimer_ExtraTime_FirstStack)
            goto INSN_182B2C9D0
        endif

		if (deathPvPTimer_ExtraTime_FirstStack <= 1000)
            goto INSN_182B2CB72
        endif

		INSN_182B2C9D0:
		System.Object[] local31 = new System.Object[4]

		if (local31 == 0)
            goto INSN_182B2CA24
        endif

		if (local31 == 0)
            goto INSN_182B2CF5A
        endif

		INSN_182B2CA24:
		local31[0] = local31

		if (local31 == 0)
            goto INSN_182B2CA77
        endif

		if (local31 == 0)
            goto INSN_182B2CF7A
        endif

		INSN_182B2CA77:
		local31[1] = local31

		if (local31 == 0)
            goto INSN_182B2CAC7
        endif

		if (local31 == 0)
            goto INSN_182B2CF9A
        endif

		INSN_182B2CAC7:
		local31[2] = local31

		if (local31 == 0)
            goto INSN_182B2CB17
        endif

		if (local31 == 0)
            goto INSN_182B2CFBA
        endif

		INSN_182B2CB17:
		local31[3] = local31

		System.String string = System.String.Format("Synced Float '(float)DeathPvPTimer_ExtraTime_FirstStack' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local31) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single deathPvPTimer_ExtraTime_FirstStack2 = this.DeathPvPTimer_ExtraTime_FirstStack

		INSN_182B2CB72:
		local33 = deathPvPTimer_ExtraTime_FirstStack2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_182B2CB86
        endif

		if (deathPvPTimer_ExtraTime_FirstStack2 <= 1000)
            goto INSN_182B2CB8A
        endif

		INSN_182B2CB86:

		INSN_182B2CB8A:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_182B2CB9D
        endif

		if (local27 <= 1000)
            goto INSN_182B2CBA0
        endif

		INSN_182B2CB9D:
		ulong local40 = 0

		INSN_182B2CBA0:
		ulong local42 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local40, local42, 1000, local43) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_182B2CBE1:

		if (item == 0)
            goto INSN_182B2CC52
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string == 0)
            goto INSN_182B2CC52
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_182B2CC52:

		if ( == 0)
            goto INSN_182B2CCC4
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_182B2CCC4
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_182B2CCC4:

		if ( == 0)
            goto INSN_182B2CF25
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_182B2CF25
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local27 > lifeTime_Duration)
            goto INSN_182B2CD14
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_182B2CEB6
        endif

		INSN_182B2CD14:
		System.Object[] local58 = new System.Object[4]

		if (local58 == 0)
            goto INSN_182B2CD68
        endif

		if (local58 == 0)
            goto INSN_182B2CFDA
        endif

		INSN_182B2CD68:
		local58[0] = local58

		if (local58 == 0)
            goto INSN_182B2CDBB
        endif

		if (local58 == 0)
            goto INSN_182B2D000
        endif

		INSN_182B2CDBB:
		local58[1] = local58

		if (local58 == 0)
            goto INSN_182B2CE0B
        endif

		if (local58 == 0)
            goto INSN_182B2D020
        endif

		INSN_182B2CE0B:
		local58[2] = local58

		if (local58 == 0)
            goto INSN_182B2CE5B
        endif

		if (local58 == 0)
            goto INSN_182B2D040
        endif

		INSN_182B2CE5B:
		local58[3] = local58

		System.String string2 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local58) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_182B2CEB6:
		local60 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_182B2CECA
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_182B2CECE
        endif

		INSN_182B2CECA:

		INSN_182B2CECE:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_182B2CEE1
        endif

		if (local27 <= 10000)
            goto INSN_182B2CEE4
        endif

		INSN_182B2CEE1:
		ulong local67 = 0

		INSN_182B2CEE4:
		ulong local69 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local67, local69, 10000, local70) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_182B2CF25:
		return
		throw new System.NullReferenceException()

		INSN_182B2CF5A:

		INSN_182B2CF7A:

		INSN_182B2CF9A:

		INSN_182B2CFBA:

		INSN_182B2CFDA:

		INSN_182B2D000:

		INSN_182B2D020:

		INSN_182B2D040:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ceecjebgfd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local4 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local4, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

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
                goto INSN_182B2C4EF
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_182B2C4EF:

		    if (boolean3 == False)
                goto INSN_182B2C520
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_182B2C520:
		endif
        

		if (local3 == 0)
            goto INSN_182B2C586
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_182B2C586
        endif
		ulong local26 = 0

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local26, 1000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.DeathPvPTimer_ExtraTime_FirstStack = single

		INSN_182B2C586:

		if (local3 == 0)
            goto INSN_182B2C5F9
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_182B2C5F9
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182B2C5F9:

		if (local3 == 0)
            goto INSN_182B2C655
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_182B2C655
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_182B2C655:

		if ( == 0)
            goto INSN_182B2C6B0
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean7 == False)
            goto INSN_182B2C6B0
        endif
		ulong local42 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local42, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single2

		INSN_182B2C6B0:
		return


