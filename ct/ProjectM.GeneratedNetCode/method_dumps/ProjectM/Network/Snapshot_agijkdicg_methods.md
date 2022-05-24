Type: Snapshot_agijkdicg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_agijkdicg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 18 = 18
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
                goto INSN_184D4F4AE
            endif

		    netBuffer.Write()

		    INSN_184D4F4AE:

		    if (item == 0)
                goto INSN_184D4F4FA
            endif
		    ProjectM.Network.NetworkId buff_Target = this.Buff_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, buff_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    .set_Item()

		    INSN_184D4F4FA:
		endif
        

		if (item == 0)
            goto INSN_184D4F575
        endif
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (item == 0)
            goto INSN_184D4F575
        endif
		ProjectM.Network.NetworkId entityCreator_Creator = this.EntityCreator_Creator

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityCreator_Creator) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean = .TryAdd()

		INSN_184D4F575:

		if (item == 0)
            goto INSN_184D4F5E6
        endif
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184D4F5E6
        endif
		ProjectM.Network.NetworkId entityOwner_Owner = this.EntityOwner_Owner

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, entityOwner_Owner) //(NetBufferOut& netBuffer, NetworkId networkId)

		.set_Item()

		INSN_184D4F5E6:
		ulong local39 = 0

		if (item == 0)
            goto INSN_184D4F857
        endif
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean) //(Boolean value)

		if (boolean == False)
            goto INSN_184D4F857
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local39 > lifeTime_Duration)
            goto INSN_184D4F646
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_184D4F7E8
        endif

		INSN_184D4F646:
		System.Object[] local43 = new System.Object[4]

		if (local43 == 0)
            goto INSN_184D4F69A
        endif

		if (local43 == 0)
            goto INSN_184D4FC8F
        endif

		INSN_184D4F69A:
		local43[0] = local43

		if (local43 == 0)
            goto INSN_184D4F6ED
        endif

		if (local43 == 0)
            goto INSN_184D4FCAF
        endif

		INSN_184D4F6ED:
		local43[1] = local43

		if (local43 == 0)
            goto INSN_184D4F73D
        endif

		if (local43 == 0)
            goto INSN_184D4FCCF
        endif

		INSN_184D4F73D:
		local43[2] = local43

		if (local43 == 0)
            goto INSN_184D4F78D
        endif

		if (local43 == 0)
            goto INSN_184D4FCEF
        endif

		INSN_184D4F78D:
		local43[3] = local43

		System.String string = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local43) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		INSN_184D4F7E8:
		local45 = lifeTime_Duration2

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184D4F7FC
        endif

		if (lifeTime_Duration2 <= 10000)
            goto INSN_184D4F800
        endif

		INSN_184D4F7FC:

		INSN_184D4F800:

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_184D4F813
        endif

		if (local39 <= 10000)
            goto INSN_184D4F816
        endif

		INSN_184D4F813:
		ulong local52 = 0

		INSN_184D4F816:
		ulong local54 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local52, local54, 10000, local55) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D4F857:

		if ( == 0)
            goto INSN_184D4FBE3
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()
		System.Boolean spawnSequenceForEntity_PlayOnSelf = this.SpawnSequenceForEntity_PlayOnSelf

		netBuffer.Write(spawnSequenceForEntity_PlayOnSelf) //(Boolean value)

		if (string == 0)
            goto INSN_184D4FB38
        endif
		System.Single spawnSequenceForEntity_Scale = this.SpawnSequenceForEntity_Scale

		if (local39 > spawnSequenceForEntity_Scale)
            goto INSN_184D4F922
        endif

		if (spawnSequenceForEntity_Scale <= 100)
            goto INSN_184D4FAC9
        endif

		INSN_184D4F922:
		System.Object[] local67 = new System.Object[4]

		if (local67 == 0)
            goto INSN_184D4F976
        endif

		if (local67 == 0)
            goto INSN_184D4FD0F
        endif

		INSN_184D4F976:
		local67[0] = local67

		if (local67 == 0)
            goto INSN_184D4F9C9
        endif

		if (local67 == 0)
            goto INSN_184D4FD35
        endif

		INSN_184D4F9C9:
		local67[1] = local67

		if (local67 == 0)
            goto INSN_184D4FA19
        endif

		if (local67 == 0)
            goto INSN_184D4FD55
        endif

		INSN_184D4FA19:
		local67[2] = local67

		if (local67 == 0)
            goto INSN_184D4FA69
        endif

		if (local67 == 0)
            goto INSN_184D4FD75
        endif

		INSN_184D4FA69:
		local67[3] = local67

		System.String string2 = System.String.Format("Synced Float '(float)SpawnSequenceForEntity_Scale' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local67) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Single spawnSequenceForEntity_Scale2 = this.SpawnSequenceForEntity_Scale

		INSN_184D4FAC9:
		local69 = spawnSequenceForEntity_Scale2

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184D4FADD
        endif

		if (spawnSequenceForEntity_Scale2 <= 100)
            goto INSN_184D4FAE1
        endif

		INSN_184D4FADD:

		INSN_184D4FAE1:

		[instruction error - managed method being called is null]

		if (string2 != 0)
            goto INSN_184D4FAF4
        endif

		if (local39 <= 100)
            goto INSN_184D4FAF7
        endif

		INSN_184D4FAF4:
		ulong local76 = 0

		INSN_184D4FAF7:
		ulong local78 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local76, local78, 100, local79) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D4FB38:

		if (string == 0)
            goto INSN_184D4FB84
        endif
		ProjectM.Network.NetworkId spawnSequenceForEntity_SecondaryTarget = this.SpawnSequenceForEntity_SecondaryTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_SecondaryTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_184D4FB84:

		if (string == 0)
            goto INSN_184D4FB97
        endif

		netBuffer.Write()

		INSN_184D4FB97:

		if (local67 == 0)
            goto INSN_184D4FBE3
        endif
		ProjectM.Network.NetworkId spawnSequenceForEntity_Target = this.SpawnSequenceForEntity_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184D4FBE3:

		if ( == 0)
            goto INSN_184D4FC55
        endif
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184D4FC55
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184D4FC55:
		return
		throw new System.NullReferenceException()

		INSN_184D4FC8F:

		INSN_184D4FCAF:

		INSN_184D4FCCF:

		INSN_184D4FCEF:

		INSN_184D4FD0F:

		INSN_184D4FD35:

		INSN_184D4FD55:

		INSN_184D4FD75:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_agijkdicg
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
                goto INSN_184D4EF0B
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184D4EF0B:

		    if (boolean3 == False)
                goto INSN_184D4EF3C
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Buff_Target = networkId

		    INSN_184D4EF3C:
		endif
        

		if (local3 == 0)
            goto INSN_184D4EFB3
        endif

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		if (boolean4 == False)
            goto INSN_184D4EFB3
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityCreator_Creator = networkId2

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D4EFB3:

		if (local3 == 0)
            goto INSN_184D4EFF2
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184D4EFF2
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EntityOwner_Owner = networkId3

		INSN_184D4EFF2:

		if (local3 == 0)
            goto INSN_184D4F04A
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184D4F04A
        endif
		ulong local38 = 0
		ulong local39 = 0
		System.Int32 2 = 2

		System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local39, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single

		INSN_184D4F04A:
		ulong local41 = 0

		if ( == 0)
            goto INSN_184D4F1AD
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()
		this.SpawnSequenceForEntity_PlayOnSelf = boolean11

		if (boolean7 == False)
            goto INSN_184D4F0E2
        endif
		ulong local52 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local52, 100, 4) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.SpawnSequenceForEntity_Scale = single2

		INSN_184D4F0E2:

		if (boolean8 == False)
            goto INSN_184D4F13E
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpawnSequenceForEntity_SecondaryTarget = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D4F13E:

		if (boolean9 == False)
            goto INSN_184D4F151
        endif

		System.Int32 int32 = netBuffer.ReadInt32()
		this.SpawnSequenceForEntity_SequenceGuid = int32

		INSN_184D4F151:

		if (boolean10 == False)
            goto INSN_184D4F1AD
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.SpawnSequenceForEntity_Target = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D4F1AD:

		if ( == 0)
            goto INSN_184D4F229
        endif

		System.Boolean boolean12 = netBuffer.ReadBoolean()

		if (boolean12 == False)
            goto INSN_184D4F229
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184D4F229:
		return


