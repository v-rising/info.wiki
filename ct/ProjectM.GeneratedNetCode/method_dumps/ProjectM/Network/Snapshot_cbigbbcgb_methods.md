Type: Snapshot_cbigbbcgb


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cbigbbcgb
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 17 = 17
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 7) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 7 = 7

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184D13415
            endif
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184D13415
            endif
		    System.Boolean _Value = this.Height_DisableCorrection._Value

		    netBuffer.Write(_Value) //(Boolean value)

		    INSN_184D13415:

		    if (item == 0)
                goto INSN_184D1342A
            endif
		    System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		    netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		    INSN_184D1342A:

		    if (item == 0)
                goto INSN_184D13868
            endif

		    System.Int32 length = .Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local31 = 0

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_184D13868
            endif

		    T item2 = .Item
		      = .

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean = .TryAdd()

		    netBuffer.Write()

		    if (constant60 <= 0xFFF)
                goto INSN_184D13689
            endif
		    System.Object[] local39 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID
		    local39[0] = local39
		    local39[1] = local39
		    local39[2] = local43
		    local39[3] = local45

		    System.String string = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local39) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_184D13689:
		    ulong local51 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local51, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)

		    if (item <= 0xFFF)
                goto INSN_184D1381A
            endif
		    System.Object[] local53 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID
		    local53[0] = local53
		    local53[1] = local53
		    local53[2] = local56
		    local53[3] = local58

		    System.String string2 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local53) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    if (item <= 0xFFF)
                goto INSN_184D1381A
            endif

		    INSN_184D1381A:
		    ulong local64 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local64, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)
		    local31 += 1

		    System.Int32 length3 = .Length

		    INSN_184D13868:
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length3) //(Boolean value)

		    if (length3 == 0)
                goto INSN_184D138D8
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_184D138D8:

		    if ( == 0)
                goto INSN_184D13C91
            endif
		    System.Int32 12 = 12

		    [instruction error - managed method being called is null]
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length3) //(Boolean value)

		    netBuffer.Write(length3) //(Boolean value)

		    netBuffer.Write(length3) //(Boolean value)

		    netBuffer.Write(length3) //(Boolean value)
		    System.Boolean spawnSequenceForEntity_PlayOnSelf = this.SpawnSequenceForEntity_PlayOnSelf

		    netBuffer.Write(spawnSequenceForEntity_PlayOnSelf) //(Boolean value)

		    if (length3 == 0)
                goto INSN_184D13BE3
            endif
		    System.Single spawnSequenceForEntity_Scale = this.SpawnSequenceForEntity_Scale
		    ulong local86 = 0

		    if (local86 > spawnSequenceForEntity_Scale)
                goto INSN_184D139C5
            endif

		    if (spawnSequenceForEntity_Scale <= 100)
                goto INSN_184D13B76
            endif

		    INSN_184D139C5:
		    System.Object[] local87 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID

		    if (local87 == 0)
                goto INSN_184D13A1C
            endif

		    if (local87 == 0)
                goto INSN_184D13D31
            endif

		    INSN_184D13A1C:
		    local87[0] = local87
		    System.Single spawnSequenceForEntity_Scale2 = this.SpawnSequenceForEntity_Scale

		    if (local87 == 0)
                goto INSN_184D13A72
            endif

		    if (local87 == 0)
                goto INSN_184D13DDD
            endif

		    INSN_184D13A72:
		    local87[1] = local87

		    if (local91 == 0)
                goto INSN_184D13AC4
            endif

		    if (local91 == 0)
                goto INSN_184D13DFD
            endif

		    INSN_184D13AC4:
		    local87[2] = local91

		    if (local91 == 0)
                goto INSN_184D13B16
            endif

		    if (local91 == 0)
                goto INSN_184D13E1D
            endif

		    INSN_184D13B16:
		    local87[3] = local91

		    System.String string3 = System.String.Format("Synced Float '(float)SpawnSequenceForEntity_Scale' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local87) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single spawnSequenceForEntity_Scale3 = this.SpawnSequenceForEntity_Scale

		    INSN_184D13B76:
		    spawnSequenceForEntity_Scale2 = spawnSequenceForEntity_Scale3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184D13B89
            endif

		    if (spawnSequenceForEntity_Scale3 <= 100)
                goto INSN_184D13B8C
            endif

		    INSN_184D13B89:

		    INSN_184D13B8C:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184D13BA0
            endif

		    if (local86 <= 100)
                goto INSN_184D13BA3
            endif

		    INSN_184D13BA0:
		    ulong local99 = 0

		    INSN_184D13BA3:
		    ulong local101 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local99, local101, 100, local102) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184D13BE3:

		    if (length3 == 0)
                goto INSN_184D13C30
            endif
		    ProjectM.Network.NetworkId spawnSequenceForEntity_SecondaryTarget = this.SpawnSequenceForEntity_SecondaryTarget

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_SecondaryTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184D13C30:

		    if (length3 == 0)
                goto INSN_184D13C44
            endif

		    netBuffer.Write()

		    INSN_184D13C44:

		    if (local91 == 0)
                goto INSN_184D13C91
            endif
		    ProjectM.Network.NetworkId spawnSequenceForEntity_Target = this.SpawnSequenceForEntity_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184D13C91:

		    if ( == 0)
                goto INSN_184D13CF1
            endif
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_184D13CF1
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184D13CF1:
		    return
		    throw new System.NullReferenceException()

		    INSN_184D13D31:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cbigbbcgb
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 7 = 7
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 7) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Double double = netBuffer.ReadDouble()
		    endif
            

		    if (local4 == 0)
                goto INSN_184D12E1F
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184D12E1F
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean3) //(Boolean value)
		    this.Height_DisableCorrection = modifiableBool

		    INSN_184D12E1F:

		    if (local4 == 0)
                goto INSN_184D12E31
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean4

		    INSN_184D12E31:

		    if (local4 == 0)
                goto INSN_184D12F77
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local32 = 0

		    if (int32 <= 0)
                goto INSN_184D12F6E
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int322 = netBuffer.ReadInt32()
		    ulong local41 = 0

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local41, 0xFFF) //(Int32 min, Int32 max)
		    ulong local44 = 0

		    System.Int32 int324 = netBuffer.ReadRangedInteger(local44, 0xFFF) //(Int32 min, Int32 max)

		    System.Int32 int325 = .Add()
		    local32 += 1

		    INSN_184D12F6E:

		    INSN_184D12F77:

		    if ( == 0)
                goto INSN_184D12FC8
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184D12FC8
            endif

		    System.Single single = netBuffer.ReadFloat()

		    System.Single single2 = netBuffer.ReadFloat()

		    System.Single single3 = netBuffer.ReadFloat()

		    System.Single single4 = netBuffer.ReadFloat()

		    INSN_184D12FC8:

		    if (local4 == 0)
                goto INSN_184D13129
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_184D1305C
            endif
		    ulong local67 = 0
		    ulong local68 = 0
		    System.Int32 4 = 4

		    System.Single single5 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local68, 100, 4) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)

		    INSN_184D1305C:
		    ulong local70 = 0

		    if (boolean7 == False)
                goto INSN_184D130BB
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D130BB:

		    if (boolean8 == False)
                goto INSN_184D130CD
            endif

		    System.Int32 int326 = netBuffer.ReadInt32()

		    INSN_184D130CD:

		    if (boolean9 == False)
                goto INSN_184D13129
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D13129:

		    if ( == 0)
                goto INSN_184D1316B
            endif

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    if (boolean11 == False)
                goto INSN_184D1316B
            endif

		    System.Single single6 = netBuffer.ReadFloat()

		    System.Single single7 = netBuffer.ReadFloat()

		    System.Single single8 = netBuffer.ReadFloat()

		    INSN_184D1316B:
		    return


