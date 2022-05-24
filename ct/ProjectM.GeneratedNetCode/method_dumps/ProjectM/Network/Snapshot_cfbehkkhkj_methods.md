Type: Snapshot_cfbehkkhkj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfbehkkhkj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local6 = 0
		System.Int32 28 = 28
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local10, 9) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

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
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 9 = 9

		    [instruction error - managed method being called is null]
		    System.Int32 10 = 10

		    [instruction error - managed method being called is null]
		    System.Int32 11 = 11

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_184333669
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184333669:

		    if (item == 0)
                goto INSN_184333A37
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_18433382B
            endif
		    System.Object[] local33 = new System.Object[4]

		    if (local33 == 0)
                goto INSN_1843336DB
            endif

		    if (local33 == 0)
                goto INSN_18433435F
            endif

		    INSN_1843336DB:
		    local33[0] = local33
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18433372A
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18433437F
            endif

		    INSN_18433372A:
		    local33[1] = castleAreaConnection_ChunkId2
		    ulong local36 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18433377A
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_18433439F
            endif

		    INSN_18433377A:
		    local33[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_1843337CB
            endif

		    if (40 == 0)
                goto INSN_1843343BF
            endif

		    INSN_1843337CB:
		    local33[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local33) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_18433382B:
		    ulong local41 = 0
		    ulong local42 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local42, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_184333A01
            endif
		    System.Object[] local44 = new System.Object[4]

		    if (local44 == 0)
                goto INSN_1843338B4
            endif

		    if (local44 == 0)
                goto INSN_1843343DF
            endif

		    INSN_1843338B4:
		    local44[0] = local44
		      = this.

		    if (local44 == 0)
                goto INSN_184333903
            endif

		    if (local44 == 0)
                goto INSN_1843343FF
            endif

		    INSN_184333903:
		    local44[1] = local44

		    if (local44 == 0)
                goto INSN_184333950
            endif

		    if (local44 == 0)
                goto INSN_18433441F
            endif

		    INSN_184333950:
		    local44[2] = local44

		    if (40 == 0)
                goto INSN_1843339A1
            endif

		    if (40 == 0)
                goto INSN_18433443F
            endif

		    INSN_1843339A1:
		    local44[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_184333A01:
		    ulong local49 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local49, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_184333A37:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_184333B1F
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local58 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184333B1F
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local58 += 1

		System.Int32 length3 = .Length

		INSN_184333B1F:
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184333B92
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_184333B92:
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184333BCD
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_184333BCD:
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)

		netBuffer.Write(boolean3) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean3 == False)
            goto INSN_184333CB2
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184333CB2:
		ulong local87 = 0

		if (boolean3 == False)
            goto INSN_184333EEB
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local87 > health_MaxRecoveryHealth)
            goto INSN_184333CDB
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184333E7E
        endif

		INSN_184333CDB:
		System.Object[] local89 = new System.Object[4]

		if (local89 == 0)
            goto INSN_184333D30
        endif

		if (local89 == 0)
            goto INSN_18433445F
        endif

		INSN_184333D30:
		local89[0] = local89

		if (local89 == 0)
            goto INSN_184333D83
        endif

		if (local89 == 0)
            goto INSN_18433448B
        endif

		INSN_184333D83:
		local89[1] = local89

		if (local89 == 0)
            goto INSN_184333DD3
        endif

		if (local89 == 0)
            goto INSN_1843344AB
        endif

		INSN_184333DD3:
		local89[2] = local89

		if (local89 == 0)
            goto INSN_184333E23
        endif

		if (local89 == 0)
            goto INSN_1843344CB
        endif

		INSN_184333E23:
		local89[3] = local89

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local89) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_184333E7E:
		local91 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184333E91
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_184333E94
        endif

		INSN_184333E91:

		INSN_184333E94:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_184333EA8
        endif

		if (local87 <= 100000)
            goto INSN_184333EAB
        endif

		INSN_184333EA8:
		ulong local98 = 0

		INSN_184333EAB:
		ulong local100 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local98, local100, 100000, local101) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184333EEB:

		if (boolean3 == False)
            goto INSN_184333F00
        endif

		netBuffer.Write(local98) //(Double source)

		INSN_184333F00:

		if (boolean3 == False)
            goto INSN_18433412D
        endif
		System.Single health_Value = this.Health_Value

		if (local87 > health_Value)
            goto INSN_184333F1D
        endif

		if (health_Value <= 100000)
            goto INSN_1843340C0
        endif

		INSN_184333F1D:
		System.Object[] local104 = new System.Object[4]

		if (local104 == 0)
            goto INSN_184333F72
        endif

		if (local104 == 0)
            goto INSN_1843344EB
        endif

		INSN_184333F72:
		local104[0] = local104

		if (local104 == 0)
            goto INSN_184333FC5
        endif

		if (local104 == 0)
            goto INSN_184334511
        endif

		INSN_184333FC5:
		local104[1] = local104

		if (local104 == 0)
            goto INSN_184334015
        endif

		if (local104 == 0)
            goto INSN_184334531
        endif

		INSN_184334015:
		local104[2] = local104

		if (local104 == 0)
            goto INSN_184334065
        endif

		if (local104 == 0)
            goto INSN_184334551
        endif

		INSN_184334065:
		local104[3] = local104

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local104) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_1843340C0:
		local106 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1843340D3
        endif

		if (health_Value2 <= 100000)
            goto INSN_1843340D6
        endif

		INSN_1843340D3:

		INSN_1843340D6:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1843340EA
        endif

		if (local87 <= 100000)
            goto INSN_1843340ED
        endif

		INSN_1843340EA:
		ulong local113 = 0

		INSN_1843340ED:
		ulong local115 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local113, local115, 100000, local116) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18433412D:
		System.Int32 21 = 21

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string4 == 0)
            goto INSN_1843341D5
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1843341D5:

		if (string4 == 0)
            goto INSN_1843341FA
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_1843341FA:

		if (string4 == 0)
            goto INSN_18433421B
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_18433421B:

		if (string4 == 0)
            goto INSN_184334254
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184334254:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 26 = 26

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1843342D6
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1843342D6:
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_18433431F
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_18433431F:
		return
		throw new System.NullReferenceException()

		INSN_18433435F:

		INSN_18433437F:

		INSN_18433439F:

		INSN_1843343BF:

		INSN_1843343DF:

		INSN_1843343FF:

		INSN_18433441F:

		INSN_18433443F:

		INSN_18433445F:

		INSN_18433448B:

		INSN_1843344AB:

		INSN_1843344CB:

		INSN_1843344EB:

		INSN_184334511:

		INSN_184334531:

		INSN_184334551:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cfbehkkhkj
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 9 = 9
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local6 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local4, local6, 9) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 8 = 8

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
		System.Int32 7 = 7

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Byte byte = netBuffer.ReadByte()
		        this.CastleAreaConnection_CastleAreaIndex = byte
		    endif
            

		    if (boolean2 == False)
                goto INSN_184332EC0
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184332EC0:

		    if (boolean3 == False)
                goto INSN_184332F06
            endif
		    ulong local32 = 0
		    System.Int32 40 = 40

		    System.Int32 int32 = netBuffer.ReadRangedInteger(local32, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int32
		    ulong local35 = 0
		    System.Int32 40 = 40

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local35, 40) //(Int32 min, Int32 max)
		    this. = int322
		    ulong local38 = 0
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.ReadRangedInteger(local38, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int323

		    INSN_184332F06:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_184332FEC
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_184332FEC
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local5 += 1

		INSN_184332FEC:

		if ( == 0)
            goto INSN_184333060
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184333060
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]
		ulong local58 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_184333060:
		ulong local59 = 0

		if ( == 0)
            goto INSN_184333088
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_184333088
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184333088:

		if ( == 0)
            goto INSN_18433309D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_18433309D:

		if ( == 0)
            goto INSN_1843331BD
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean12

		if (boolean8 == False)
            goto INSN_18433311A
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_18433311A:

		if (boolean9 == False)
            goto INSN_184333161
        endif
		ulong local81 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local81, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_184333161:

		if (boolean10 == False)
            goto INSN_184333176
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184333176:

		if (boolean11 == False)
            goto INSN_1843331BD
        endif
		ulong local85 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local85, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_1843331BD:

		if ( == 0)
            goto INSN_18433329F
        endif

		System.Boolean boolean13 = netBuffer.ReadBoolean()
		boolean8 = boolean13

		System.Boolean boolean14 = netBuffer.ReadBoolean()
		boolean9 = boolean14

		System.Boolean boolean15 = netBuffer.ReadBoolean()
		boolean10 = boolean15

		System.Boolean boolean16 = netBuffer.ReadBoolean()
		boolean11 = boolean16

		if (boolean8 == False)
            goto INSN_184333211
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_184333211:

		if (boolean9 == False)
            goto INSN_184333236
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_184333236:

		if (boolean10 == False)
            goto INSN_184333250
        endif
		ulong local102 = 0
		System.Int32 3 = 3

		System.Int32 int326 = netBuffer.ReadRangedInteger(local102, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		INSN_184333250:

		if (boolean11 == False)
            goto INSN_184333291
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant107

		INSN_184333291:

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean17

		INSN_18433329F:

		if ( == 0)
            goto INSN_184333318
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_184333318
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184333318:

		if ( == 0)
            goto INSN_18433335B
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_18433335B
        endif
		ulong local117 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local117, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int327

		INSN_18433335B:
		return


