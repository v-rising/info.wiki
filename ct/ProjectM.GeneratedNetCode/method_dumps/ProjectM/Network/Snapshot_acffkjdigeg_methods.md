Type: Snapshot_acffkjdigeg


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acffkjdigeg
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 19 = 19
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 8) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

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
		    System.Int32 8 = 8

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184EFB60A
            endif
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    if (item == 0)
                goto INSN_184EFB60A
            endif
		    System.Boolean _Value = this.Height_DisableCorrection._Value

		    netBuffer.Write(_Value) //(Boolean value)

		    INSN_184EFB60A:

		    if (item == 0)
                goto INSN_184EFB61F
            endif
		    System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		    netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		    INSN_184EFB61F:

		    if (item == 0)
                goto INSN_184EFBA58
            endif

		    System.Int32 length = .Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local32 = 0

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_184EFBA58
            endif

		    T item2 = .Item
		      = .

		    ProjectM.Network.NetworkSync.WriteNetworkId()

		    System.Boolean boolean = .TryAdd()

		    netBuffer.Write()

		    if (constant62 <= 0xFFF)
                goto INSN_184EFB879
            endif
		    System.Object[] local40 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID = data.PrefabGUID
		    local40[0] = local40
		    local40[1] = local40
		    local40[2] = local44
		    local40[3] = local46

		    System.String string = System.String.Format("Synced Integer '(int)element.MaxStacksOverride' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local40) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_184EFB879:
		    ulong local52 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local52, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)

		    if (item <= 0xFFF)
                goto INSN_184EFBA0A
            endif
		    System.Object[] local54 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID2 = data.PrefabGUID
		    local54[0] = local54
		    local54[1] = local54
		    local54[2] = local57
		    local54[3] = local59

		    System.String string2 = System.String.Format("Synced Integer '(int)element.Stacks' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local54) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    if (item <= 0xFFF)
                goto INSN_184EFBA0A
            endif

		    INSN_184EFBA0A:
		    ulong local65 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local65, 0xFFF, 0xFFF) //(Int32 min, Int32 max, Int32 value)
		    local32 += 1

		    System.Int32 length3 = .Length

		    INSN_184EFBA58:
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length3) //(Boolean value)

		    if (length3 == 0)
                goto INSN_184EFBAC8
            endif

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()
		      = this.

		    netBuffer.Write()

		    INSN_184EFBAC8:

		    if ( == 0)
                goto INSN_184EFBE81
            endif
		    System.Int32 13 = 13

		    [instruction error - managed method being called is null]
		    System.Int32 14 = 14

		    [instruction error - managed method being called is null]
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]

		    netBuffer.Write(length3) //(Boolean value)

		    netBuffer.Write(length3) //(Boolean value)

		    netBuffer.Write(length3) //(Boolean value)

		    netBuffer.Write(length3) //(Boolean value)
		    System.Boolean spawnSequenceForEntity_PlayOnSelf = this.SpawnSequenceForEntity_PlayOnSelf

		    netBuffer.Write(spawnSequenceForEntity_PlayOnSelf) //(Boolean value)

		    if (length3 == 0)
                goto INSN_184EFBDD3
            endif
		    System.Single spawnSequenceForEntity_Scale = this.SpawnSequenceForEntity_Scale
		    ulong local87 = 0

		    if (local87 > spawnSequenceForEntity_Scale)
                goto INSN_184EFBBB5
            endif

		    if (spawnSequenceForEntity_Scale <= 100)
                goto INSN_184EFBD66
            endif

		    INSN_184EFBBB5:
		    System.Object[] local88 = new System.Object[4]
		    ProjectM.PrefabGUID prefabGUID3 = data.PrefabGUID

		    if (local88 == 0)
                goto INSN_184EFBC0C
            endif

		    if (local88 == 0)
                goto INSN_184EFBF96
            endif

		    INSN_184EFBC0C:
		    local88[0] = local88
		    System.Single spawnSequenceForEntity_Scale2 = this.SpawnSequenceForEntity_Scale

		    if (local88 == 0)
                goto INSN_184EFBC62
            endif

		    if (local88 == 0)
                goto INSN_184EFC042
            endif

		    INSN_184EFBC62:
		    local88[1] = local88

		    if (local92 == 0)
                goto INSN_184EFBCB4
            endif

		    if (local92 == 0)
                goto INSN_184EFC062
            endif

		    INSN_184EFBCB4:
		    local88[2] = local92

		    if (local92 == 0)
                goto INSN_184EFBD06
            endif

		    if (local92 == 0)
                goto INSN_184EFC082
            endif

		    INSN_184EFBD06:
		    local88[3] = local92

		    System.String string3 = System.String.Format("Synced Float '(float)SpawnSequenceForEntity_Scale' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local88) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single spawnSequenceForEntity_Scale3 = this.SpawnSequenceForEntity_Scale

		    INSN_184EFBD66:
		    spawnSequenceForEntity_Scale2 = spawnSequenceForEntity_Scale3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184EFBD79
            endif

		    if (spawnSequenceForEntity_Scale3 <= 100)
                goto INSN_184EFBD7C
            endif

		    INSN_184EFBD79:

		    INSN_184EFBD7C:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184EFBD90
            endif

		    if (local87 <= 100)
                goto INSN_184EFBD93
            endif

		    INSN_184EFBD90:
		    ulong local100 = 0

		    INSN_184EFBD93:
		    ulong local102 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local100, local102, 100, local103) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184EFBDD3:

		    if (length3 == 0)
                goto INSN_184EFBE20
            endif
		    ProjectM.Network.NetworkId spawnSequenceForEntity_SecondaryTarget = this.SpawnSequenceForEntity_SecondaryTarget

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_SecondaryTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184EFBE20:

		    if (length3 == 0)
                goto INSN_184EFBE34
            endif

		    netBuffer.Write()

		    INSN_184EFBE34:

		    if (local92 == 0)
                goto INSN_184EFBE81
            endif
		    ProjectM.Network.NetworkId spawnSequenceForEntity_Target = this.SpawnSequenceForEntity_Target

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, spawnSequenceForEntity_Target) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184EFBE81:

		    if ( == 0)
                goto INSN_184EFBEF6
            endif
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean3) //(Boolean value)

		    if (boolean3 == False)
                goto INSN_184EFBEF6
            endif
		    ProjectM.Network.NetworkId team_Value = this.Team_Value

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean4 = .TryAdd()

		    INSN_184EFBEF6:

		    if ( == 0)
                goto INSN_184EFBF56
            endif
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]

		    netBuffer.Write(boolean4) //(Boolean value)

		    if (boolean4 == False)
                goto INSN_184EFBF56
            endif

		    netBuffer.Write()
		    System.Single single = this.Translation_Value.y

		    netBuffer.Write(single) //(Single source)
		    System.Single single2 = this.Translation_Value.z

		    netBuffer.Write(single2) //(Single source)

		    INSN_184EFBF56:
		    return
		    throw new System.NullReferenceException()

		    INSN_184EFBF96:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acffkjdigeg
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 8 = 8
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 8) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 7 = 7

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		[instruction error - managed method being called is null]
		System.Int32 4 = 4

		[instruction error - managed method being called is null]
		System.Int32 5 = 5

		[instruction error - managed method being called is null]
		System.Int32 6 = 6

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Double double = netBuffer.ReadDouble()
		    endif
            

		    if (local4 == 0)
                goto INSN_184EFAF9F
            endif

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    if (boolean2 == False)
                goto INSN_184EFAF9F
            endif

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean3) //(Boolean value)
		    this.Height_DisableCorrection = modifiableBool

		    INSN_184EFAF9F:

		    if (local4 == 0)
                goto INSN_184EFAFB1
            endif

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean4

		    INSN_184EFAFB1:

		    if (local4 == 0)
                goto INSN_184EFB0DF
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_InventoryBuffer.Clear()
		    ulong local33 = 0

		    if (int32 <= 0)
                goto INSN_184EFB0DF
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int322 = netBuffer.ReadInt32()
		    ulong local42 = 0

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local42, 0xFFF) //(Int32 min, Int32 max)
		    ulong local45 = 0

		    System.Int32 int324 = netBuffer.ReadRangedInteger(local45, 0xFFF) //(Int32 min, Int32 max)

		    System.Int32 int325 = .Add()
		    local33 += 1

		    INSN_184EFB0DF:

		    if ( == 0)
                goto INSN_184EFB133
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184EFB133
            endif

		    System.Single single = netBuffer.ReadFloat()
		    this.Rotation_Value = single

		    System.Single single2 = netBuffer.ReadFloat()
		    this. = single2

		    System.Single single3 = netBuffer.ReadFloat()
		    this. = single3

		    System.Single single4 = netBuffer.ReadFloat()
		    this. = single4

		    INSN_184EFB133:

		    if ( == 0)
                goto INSN_184EFB296
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()
		    this.SpawnSequenceForEntity_PlayOnSelf = boolean10

		    if (boolean6 == False)
                goto INSN_184EFB1C9
            endif
		    ulong local68 = 0
		    ulong local69 = 0
		    System.Int32 4 = 4

		    System.Single single5 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local69, 100, 4) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.SpawnSequenceForEntity_Scale = single5

		    INSN_184EFB1C9:
		    ulong local71 = 0

		    if (boolean7 == False)
                goto INSN_184EFB228
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpawnSequenceForEntity_SecondaryTarget = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EFB228:

		    if (boolean8 == False)
                goto INSN_184EFB23A
            endif

		    System.Int32 int326 = netBuffer.ReadInt32()
		    this.SpawnSequenceForEntity_SequenceGuid = int326

		    INSN_184EFB23A:

		    if (boolean9 == False)
                goto INSN_184EFB296
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.SpawnSequenceForEntity_Target = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EFB296:

		    if ( == 0)
                goto INSN_184EFB306
            endif

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    if (boolean11 == False)
                goto INSN_184EFB306
            endif

		    ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId4

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EFB306:

		    if ( == 0)
                goto INSN_184EFB348
            endif

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    if (boolean12 == False)
                goto INSN_184EFB348
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.Translation_Value = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.Translation_Value.y = single7

		    System.Single single8 = netBuffer.ReadFloat()
		    this.Translation_Value.z = single8

		    INSN_184EFB348:
		    return


