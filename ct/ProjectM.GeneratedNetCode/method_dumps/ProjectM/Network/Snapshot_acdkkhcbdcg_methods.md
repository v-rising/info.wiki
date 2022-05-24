Type: Snapshot_acdkkhcbdcg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acdkkhcbdcg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 5) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (item != 0)

		    netBuffer.Write()
		endif
        

		if (item == 0)
            goto INSN_184FB553B
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_184FB553B
        endif

		T item2 = .Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean = .TryAdd()

		netBuffer.Write()

		if (constant49 <= 0xFFF)
            goto INSN_184FB5358
        endif
		System.Object[] local28 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID = data.PrefabGUID
		local28[0] = local28
		local28[1] = local28
		local28[2] = local32
		local28[3] = local34

		System.String string = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local28) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_184FB5358:
		ulong local40 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger(local40, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)

		if (item <= 0xFFF)
            goto INSN_184FB54E8
        endif
		System.Object[] local42 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID
		local42[0] = local42
		local42[1] = local42
		local42[2] = local45
		local42[3] = local47

		System.String string2 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local42) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)

		if (item <= 0xFFF)
            goto INSN_184FB54E8
        endif

		INSN_184FB54E8:
		ulong local53 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local53, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)
		local6 += 1

		System.Int32 length3 = .Length

		INSN_184FB553B:

		if ( == 0)
            goto INSN_184FB55B0
        endif
		System.Int32 6 = 6

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184FB55B0
        endif

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()
		  = this.

		netBuffer.Write()

		INSN_184FB55B0:

		if (0xFFF == 0)
            goto INSN_184FB596D
        endif
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)
		System.Boolean spawnSequenceForEntity_PlayOnSelf = this.SpawnSequenceForEntity_PlayOnSelf

		netBuffer.Write(spawnSequenceForEntity_PlayOnSelf) //(Boolean value)

		if (length3 == 0)
            goto INSN_184FB58BC
        endif
		System.Single spawnSequenceForEntity_Scale = this.SpawnSequenceForEntity_Scale
		ulong local75 = 0

		if (local75 > spawnSequenceForEntity_Scale)
            goto INSN_184FB569D
        endif

		if (spawnSequenceForEntity_Scale <= 100)
            goto INSN_184FB584F
        endif

		INSN_184FB569D:
		System.Object[] local76 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID

		if (local76 == 0)
            goto INSN_184FB56F3
        endif

		if (local76 == 0)
            goto INSN_184FB5A10
        endif

		INSN_184FB56F3:
		local76[0] = local76
		System.Single spawnSequenceForEntity_Scale2 = this.SpawnSequenceForEntity_Scale

		if (local76 == 0)
            goto INSN_184FB574A
        endif

		if (local76 == 0)
            goto INSN_184FB5ABC
        endif

		INSN_184FB574A:
		local76[1] = local76

		if (local80 == 0)
            goto INSN_184FB579C
        endif

		if (local80 == 0)
            goto INSN_184FB5ADC
        endif

		INSN_184FB579C:
		local76[2] = local80

		if (local80 == 0)
            goto INSN_184FB57EE
        endif

		if (local80 == 0)
            goto INSN_184FB5AFC
        endif

		INSN_184FB57EE:
		local76[3] = local80

		System.String string3 = System.String.Format("Synced Float '(float)SpawnSequenceForEntity_Scale' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local76) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single spawnSequenceForEntity_Scale3 = this.SpawnSequenceForEntity_Scale

		INSN_184FB584F:
		spawnSequenceForEntity_Scale2 = spawnSequenceForEntity_Scale3

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184FB5862
        endif

		if (spawnSequenceForEntity_Scale3 <= 100)
            goto INSN_184FB5865
        endif

		INSN_184FB5862:

		INSN_184FB5865:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184FB5879
        endif

		if (local75 <= 100)
            goto INSN_184FB587C
        endif

		INSN_184FB5879:
		ulong local88 = 0

		INSN_184FB587C:
		ulong local90 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local88, local90, 100, local91) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184FB58BC:

		if (length3 == 0)
            goto INSN_184FB590A
        endif
		ProjectM.Network.NetworkId spawnSequenceForEntity_SecondaryTarget = this.SpawnSequenceForEntity_SecondaryTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_SecondaryTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean2 = .TryAdd()

		INSN_184FB590A:

		if (length3 == 0)
            goto INSN_184FB591F
        endif

		netBuffer.Write()

		INSN_184FB591F:

		if (local80 == 0)
            goto INSN_184FB596D
        endif
		ProjectM.Network.NetworkId spawnSequenceForEntity_Target = this.SpawnSequenceForEntity_Target

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184FB596D:

		if ( == 0)
            goto INSN_184FB59D0
        endif
		System.Int32 12 = 12

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184FB59D0
        endif

		netBuffer.Write()
		System.Single single = this.Translation_Value.y

		netBuffer.Write(single) //(Single source)
		System.Single single2 = this.Translation_Value.z

		netBuffer.Write(single2) //(Single source)

		INSN_184FB59D0:
		return
		throw new System.NullReferenceException()

		INSN_184FB5A10:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acdkkhcbdcg
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 5 = 5
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 5) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean
		endif
        

		if (local4 == 0)
            goto INSN_184FB4CB8
        endif

		System.Int32 int32 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_InventoryBuffer.Clear()
		ulong local20 = 0

		if (int32 <= 0)
            goto INSN_184FB4CAF
        endif

		ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int322 = netBuffer.ReadInt32()
		ulong local29 = 0

		System.Int32 int323 = netBuffer.ReadRangedInteger(local29, 0xFFF) //(Int32 min, Int32 max)
		ulong local32 = 0

		System.Int32 int324 = netBuffer.ReadRangedInteger(local32, 0xFFF) //(Int32 min, Int32 max)

		System.Int32 int325 = buffer_InventoryBuffer.Add()
		local20 += 1

		INSN_184FB4CAF:

		INSN_184FB4CB8:

		if ( == 0)
            goto INSN_184FB4D0D
        endif

		System.Boolean boolean2 = netBuffer.ReadBoolean()

		if (boolean2 == False)
            goto INSN_184FB4D0D
        endif

		System.Single single = netBuffer.ReadFloat()

		System.Single single2 = netBuffer.ReadFloat()

		System.Single single3 = netBuffer.ReadFloat()

		System.Single single4 = netBuffer.ReadFloat()

		INSN_184FB4D0D:

		if (local4 == 0)
            goto INSN_184FB4E71
        endif

		System.Boolean boolean3 = netBuffer.ReadBoolean()

		System.Boolean boolean4 = netBuffer.ReadBoolean()

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()

		if (boolean3 == False)
            goto INSN_184FB4DA3
        endif
		ulong local55 = 0
		ulong local56 = 0
		System.Int32 4 = 4

		System.Single single5 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local56, 100, 4) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)

		INSN_184FB4DA3:
		ulong local58 = 0

		if (boolean4 == False)
            goto INSN_184FB4E02
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FB4E02:

		if (boolean5 == False)
            goto INSN_184FB4E15
        endif

		System.Int32 int326 = netBuffer.ReadInt32()

		INSN_184FB4E15:

		if (boolean6 == False)
            goto INSN_184FB4E71
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184FB4E71:

		if ( == 0)
            goto INSN_184FB4EE6
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		if (boolean8 == False)
            goto INSN_184FB4EE6
        endif

		System.Single single6 = netBuffer.ReadFloat()

		System.Single single7 = netBuffer.ReadFloat()

		System.Single single8 = netBuffer.ReadFloat()

		INSN_184FB4EE6:
		return


