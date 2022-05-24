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
                goto INSN_182B2DFF9
            endif
		    ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182B2DFF9:

		    if (item == 0)
                goto INSN_182B2E3C7
            endif
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId <= 40)
                goto INSN_182B2E1BB
            endif
		    System.Object[] local33 = new System.Object[4]

		    if (local33 == 0)
                goto INSN_182B2E06B
            endif

		    if (local33 == 0)
                goto INSN_182B2ECEF
            endif

		    INSN_182B2E06B:
		    local33[0] = local33
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182B2E0BA
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182B2ED0F
            endif

		    INSN_182B2E0BA:
		    local33[1] = castleAreaConnection_ChunkId2
		    ulong local36 = 0

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182B2E10A
            endif

		    if (castleAreaConnection_ChunkId2 == 0)
                goto INSN_182B2ED2F
            endif

		    INSN_182B2E10A:
		    local33[2] = castleAreaConnection_ChunkId2

		    if (40 == 0)
                goto INSN_182B2E15B
            endif

		    if (40 == 0)
                goto INSN_182B2ED4F
            endif

		    INSN_182B2E15B:
		    local33[3] = 40

		    System.String string = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local33) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		    INSN_182B2E1BB:
		    ulong local41 = 0
		    ulong local42 = 0

		    System.Int32 int32 = netBuffer.WriteRangedInteger(local42, 40, 40) //(Int32 min, Int32 max, Int32 value)
		      = this.

		    if (int32 <= 40)
                goto INSN_182B2E391
            endif
		    System.Object[] local44 = new System.Object[4]

		    if (local44 == 0)
                goto INSN_182B2E244
            endif

		    if (local44 == 0)
                goto INSN_182B2ED6F
            endif

		    INSN_182B2E244:
		    local44[0] = local44
		      = this.

		    if (local44 == 0)
                goto INSN_182B2E293
            endif

		    if (local44 == 0)
                goto INSN_182B2ED8F
            endif

		    INSN_182B2E293:
		    local44[1] = local44

		    if (local44 == 0)
                goto INSN_182B2E2E0
            endif

		    if (local44 == 0)
                goto INSN_182B2EDAF
            endif

		    INSN_182B2E2E0:
		    local44[2] = local44

		    if (40 == 0)
                goto INSN_182B2E331
            endif

		    if (40 == 0)
                goto INSN_182B2EDCF
            endif

		    INSN_182B2E331:
		    local44[3] = 40

		    System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local44) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		      = this.

		    INSN_182B2E391:
		    ulong local49 = 0

		    System.Int32 int322 = netBuffer.WriteRangedInteger(local49, 40, 40) //(Int32 min, Int32 max, Int32 value)
		    System.Int32 2 = 2

		    System.Int32 int323 = netBuffer.WriteRangedInteger()

		    INSN_182B2E3C7:
		    System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		    netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)
		endif
        

		if (item == 0)
            goto INSN_182B2E4AF
        endif

		System.Int32 length = netBuffer.Length

		netBuffer.Write(length) //(Int32 source)
		ulong local58 = 0

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_182B2E4AF
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item2 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean2 = .TryAdd()
		local58 += 1

		System.Int32 length3 = .Length

		INSN_182B2E4AF:
		System.Int32 13 = 13

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_182B2E522
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean3 = .TryAdd()

		INSN_182B2E522:
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean3) //(Boolean value)

		if (boolean3 == False)
            goto INSN_182B2E55D
        endif

		netBuffer.Write(boolean3) //(Double source)

		INSN_182B2E55D:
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
            goto INSN_182B2E642
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_182B2E642:
		ulong local87 = 0

		if (boolean3 == False)
            goto INSN_182B2E87B
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local87 > health_MaxRecoveryHealth)
            goto INSN_182B2E66B
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_182B2E80E
        endif

		INSN_182B2E66B:
		System.Object[] local89 = new System.Object[4]

		if (local89 == 0)
            goto INSN_182B2E6C0
        endif

		if (local89 == 0)
            goto INSN_182B2EDEF
        endif

		INSN_182B2E6C0:
		local89[0] = local89

		if (local89 == 0)
            goto INSN_182B2E713
        endif

		if (local89 == 0)
            goto INSN_182B2EE1B
        endif

		INSN_182B2E713:
		local89[1] = local89

		if (local89 == 0)
            goto INSN_182B2E763
        endif

		if (local89 == 0)
            goto INSN_182B2EE3B
        endif

		INSN_182B2E763:
		local89[2] = local89

		if (local89 == 0)
            goto INSN_182B2E7B3
        endif

		if (local89 == 0)
            goto INSN_182B2EE5B
        endif

		INSN_182B2E7B3:
		local89[3] = local89

		System.String string3 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local89) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_182B2E80E:
		local91 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_182B2E821
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_182B2E824
        endif

		INSN_182B2E821:

		INSN_182B2E824:

		[instruction error - managed method being called is null]

		if (string3 != 0)
            goto INSN_182B2E838
        endif

		if (local87 <= 100000)
            goto INSN_182B2E83B
        endif

		INSN_182B2E838:
		ulong local98 = 0

		INSN_182B2E83B:
		ulong local100 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local98, local100, 100000, local101) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_182B2E87B:

		if (boolean3 == False)
            goto INSN_182B2E890
        endif

		netBuffer.Write(local98) //(Double source)

		INSN_182B2E890:

		if (boolean3 == False)
            goto INSN_182B2EABD
        endif
		System.Single health_Value = this.Health_Value

		if (local87 > health_Value)
            goto INSN_182B2E8AD
        endif

		if (health_Value <= 100000)
            goto INSN_182B2EA50
        endif

		INSN_182B2E8AD:
		System.Object[] local104 = new System.Object[4]

		if (local104 == 0)
            goto INSN_182B2E902
        endif

		if (local104 == 0)
            goto INSN_182B2EE7B
        endif

		INSN_182B2E902:
		local104[0] = local104

		if (local104 == 0)
            goto INSN_182B2E955
        endif

		if (local104 == 0)
            goto INSN_182B2EEA1
        endif

		INSN_182B2E955:
		local104[1] = local104

		if (local104 == 0)
            goto INSN_182B2E9A5
        endif

		if (local104 == 0)
            goto INSN_182B2EEC1
        endif

		INSN_182B2E9A5:
		local104[2] = local104

		if (local104 == 0)
            goto INSN_182B2E9F5
        endif

		if (local104 == 0)
            goto INSN_182B2EEE1
        endif

		INSN_182B2E9F5:
		local104[3] = local104

		System.String string4 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local104) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_182B2EA50:
		local106 = health_Value2

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_182B2EA63
        endif

		if (health_Value2 <= 100000)
            goto INSN_182B2EA66
        endif

		INSN_182B2EA63:

		INSN_182B2EA66:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_182B2EA7A
        endif

		if (local87 <= 100000)
            goto INSN_182B2EA7D
        endif

		INSN_182B2EA7A:
		ulong local113 = 0

		INSN_182B2EA7D:
		ulong local115 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local113, local115, 100000, local116) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_182B2EABD:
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
            goto INSN_182B2EB65
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_182B2EB65:

		if (string4 == 0)
            goto INSN_182B2EB8A
        endif

		netBuffer.Write()
		System.Single single = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single) //(Single source)

		INSN_182B2EB8A:

		if (string4 == 0)
            goto INSN_182B2EBAB
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_182B2EBAB:

		if (string4 == 0)
            goto INSN_182B2EBE4
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_182B2EBE4:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)
		System.Int32 26 = 26

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_182B2EC66
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_182B2EC66:
		System.Int32 27 = 27

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean4) //(Boolean value)

		if (boolean4 == False)
            goto INSN_182B2ECAF
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_182B2ECAF:
		return
		throw new System.NullReferenceException()

		INSN_182B2ECEF:

		INSN_182B2ED0F:

		INSN_182B2ED2F:

		INSN_182B2ED4F:

		INSN_182B2ED6F:

		INSN_182B2ED8F:

		INSN_182B2EDAF:

		INSN_182B2EDCF:

		INSN_182B2EDEF:

		INSN_182B2EE1B:

		INSN_182B2EE3B:

		INSN_182B2EE5B:

		INSN_182B2EE7B:

		INSN_182B2EEA1:

		INSN_182B2EEC1:

		INSN_182B2EEE1:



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
                goto INSN_182B2D850
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_182B2D850:

		    if (boolean3 == False)
                goto INSN_182B2D896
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

		    INSN_182B2D896:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4
		endif
        

		if (local4 == 0)
            goto INSN_182B2D97C
        endif

		System.Int32 int324 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_CastleBuildingAttachedChildrenBuffer.Clear()

		if (int324 <= 0)
            goto INSN_182B2D97C
        endif

		ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int325 = .Add(networkId2) //(T elem)
		local5 += 1

		INSN_182B2D97C:

		if ( == 0)
            goto INSN_182B2D9F0
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_182B2D9F0
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.CastleHeartConnection_CastleHeartEntity = networkId3

		[instruction error - managed method being called is null]
		ulong local58 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_182B2D9F0:
		ulong local59 = 0

		if ( == 0)
            goto INSN_182B2DA18
        endif

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		if (boolean6 == False)
            goto INSN_182B2DA18
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_182B2DA18:

		if ( == 0)
            goto INSN_182B2DA2D
        endif

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.DismantleDestroyData_WasDismantled = boolean7

		INSN_182B2DA2D:

		if ( == 0)
            goto INSN_182B2DB4D
        endif

		System.Boolean boolean8 = netBuffer.ReadBoolean()

		System.Boolean boolean9 = netBuffer.ReadBoolean()

		System.Boolean boolean10 = netBuffer.ReadBoolean()

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		System.Boolean boolean12 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean12

		if (boolean8 == False)
            goto INSN_182B2DAAA
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.Health_MaxHealth._Identifier = _Identifier

		INSN_182B2DAAA:

		if (boolean9 == False)
            goto INSN_182B2DAF1
        endif
		ulong local81 = 0

		System.Single single2 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local81, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single2

		INSN_182B2DAF1:

		if (boolean10 == False)
            goto INSN_182B2DB06
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_182B2DB06:

		if (boolean11 == False)
            goto INSN_182B2DB4D
        endif
		ulong local85 = 0

		System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local85, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single3

		INSN_182B2DB4D:

		if ( == 0)
            goto INSN_182B2DC2F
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
            goto INSN_182B2DBA1
        endif

		System.Single single4 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Height = single4

		INSN_182B2DBA1:

		if (boolean9 == False)
            goto INSN_182B2DBC6
        endif

		System.Single single5 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos = single5

		System.Single single6 = netBuffer.ReadFloat()
		this.StaticTransformCompatible_NonStaticTransform_Pos.y = single6

		INSN_182B2DBC6:

		if (boolean10 == False)
            goto INSN_182B2DBE0
        endif
		ulong local102 = 0
		System.Int32 3 = 3

		System.Int32 int326 = netBuffer.ReadRangedInteger(local102, 3) //(Int32 min, Int32 max)
		this.StaticTransformCompatible_NonStaticTransform_Rotation = int326

		INSN_182B2DBE0:

		if (boolean11 == False)
            goto INSN_182B2DC21
        endif

		ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		this.StaticTransformCompatible_StaticTransform = constant107

		INSN_182B2DC21:

		System.Boolean boolean17 = netBuffer.ReadBoolean()
		this.StaticTransformCompatible_UseStaticTransform = boolean17

		INSN_182B2DC2F:

		if ( == 0)
            goto INSN_182B2DCA8
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		if (boolean18 == False)
            goto INSN_182B2DCA8
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId4

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182B2DCA8:

		if ( == 0)
            goto INSN_182B2DCEB
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_182B2DCEB
        endif
		ulong local117 = 0

		System.Int32 int327 = netBuffer.ReadRangedInteger(local117, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int327

		INSN_182B2DCEB:
		return


