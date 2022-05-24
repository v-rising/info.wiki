Type: Snapshot_aghifcfffi


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aghifcfffi
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ActiveServantMission>& buffer_ActiveServantMission, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>& buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local7 = 0
		System.Int32 38 = 38
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local8 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local8 += 1
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 13) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]
		ulong local28 = 0

		if (item != 0)

		    System.Int32 length = .Length

		    netBuffer.Write(length) //(Int32 source)
		    ulong local32 = 0

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        T item2 = .Item
		          = .
		          = .

		        netBuffer.Write()

		        if (local28 <= constant74)
		        endif
                
		        System.Object[] local38 = new System.Object[4]
		        local38[0] = local38
		        local38[1] = local38
		        local38[2] = local42
		        local38[3] = local42

		        System.String string = System.String.Format("Synced Float '(float)element.MissionLength' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local38) //(String format, Object[] args)
		        ulong local46 = 0

		        UnityEngine.Debug.LogError(string) //(Object message)

		        System.Single single = Unity.Mathematics.math.clamp()

		        ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, single, local28, 0x47C35000, local50) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		        netBuffer.Write(single) //(Double source)

		        netBuffer.Write(local46) //(Int32 source)

		        ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, local46) //(NetBufferOut& netBuffer, NetworkId networkId)

		        System.Boolean boolean = .TryAdd()

		        ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, local46) //(NetBufferOut& netBuffer, NetworkId networkId)

		        System.Boolean boolean2 = .TryAdd()

		        ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, local46) //(NetBufferOut& netBuffer, NetworkId networkId)

		        System.Boolean boolean3 = .TryAdd()
		        local32 += 1

		        System.Int32 length3 = .Length
		    endif
            
		endif
        

		if ( == 0)
            goto INSN_1835CB2DE
        endif
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (item == 0)
            goto INSN_1835CAE95
        endif

		netBuffer.Write()

		INSN_1835CAE95:

		if (item == 0)
            goto INSN_1835CAEE2
        endif
		ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_1835CAEE2:

		if (item == 0)
            goto INSN_1835CB2CE
        endif
		ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		if (castleAreaConnection_ChunkId <= 40)
            goto INSN_1835CB0B3
        endif
		System.Object[] local73 = new System.Object[4]

		if (local73 == 0)
            goto INSN_1835CAF5B
        endif

		if (local73 == 0)
            goto INSN_1835CBDBF
        endif

		INSN_1835CAF5B:
		local73[0] = local73
		ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		if (castleAreaConnection_ChunkId2 == 0)
            goto INSN_1835CAFAD
        endif

		if (castleAreaConnection_ChunkId2 == 0)
            goto INSN_1835CBE25
        endif

		INSN_1835CAFAD:
		local73[1] = castleAreaConnection_ChunkId2
		ulong local76 = 0

		if (local77 == 0)
            goto INSN_1835CAFFF
        endif

		if (local77 == 0)
            goto INSN_1835CBE45
        endif

		INSN_1835CAFFF:
		local73[2] = local77

		if (local79 == 0)
            goto INSN_1835CB052
        endif

		if (local79 == 0)
            goto INSN_1835CBE65
        endif

		INSN_1835CB052:
		local73[3] = local79

		System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local73) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		INSN_1835CB0B3:
		ulong local84 = 0
		ulong local85 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger(local85, 40, 40) //(Int32 min, Int32 max, Int32 value)
		  = this.

		if (int32 <= 40)
            goto INSN_1835CB298
        endif
		System.Object[] local87 = new System.Object[4]

		if (local87 == 0)
            goto INSN_1835CB143
        endif

		if (local87 == 0)
            goto INSN_1835CBE85
        endif

		INSN_1835CB143:
		local87[0] = local87
		  = this.

		if (local87 == 0)
            goto INSN_1835CB195
        endif

		if (local87 == 0)
            goto INSN_1835CBEA5
        endif

		INSN_1835CB195:
		local87[1] = local87

		if (local89 == 0)
            goto INSN_1835CB1E4
        endif

		if (local89 == 0)
            goto INSN_1835CBEC5
        endif

		INSN_1835CB1E4:
		local87[2] = local89

		if (local91 == 0)
            goto INSN_1835CB237
        endif

		if (local91 == 0)
            goto INSN_1835CBEE5
        endif

		INSN_1835CB237:
		local87[3] = local91

		System.String string3 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local87) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		  = this.

		INSN_1835CB298:
		ulong local95 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local95, 40, 40) //(Int32 min, Int32 max, Int32 value)
		System.Int32 2 = 2

		System.Int32 int323 = netBuffer.WriteRangedInteger()

		INSN_1835CB2CE:
		System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)

		INSN_1835CB2DE:

		if (item == 0)
            goto INSN_1835CB3C0
        endif

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local105 = 0

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_1835CB3C0
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item3 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean5 = .TryAdd()
		local105 += 1

		System.Int32 length6 = .Length

		INSN_1835CB3C0:

		if ( == 0)
            goto INSN_1835CB49C
        endif

		System.Int32 length7 = .Length

		netBuffer.Write(length7) //(Int32 source)
		ulong local116 = 0

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_1835CB49C
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item4 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()
		local116 += 1

		System.Int32 length9 = .Length

		INSN_1835CB49C:

		if ( == 0)
            goto INSN_1835CB511
        endif
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(length9) //(Boolean value)

		if (length9 == 0)
            goto INSN_1835CB511
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_1835CB511:

		if ( == 0)
            goto INSN_1835CB54F
        endif
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)

		if (boolean7 == False)
            goto INSN_1835CB54F
        endif

		netBuffer.Write(boolean7) //(Double source)

		INSN_1835CB54F:

		if ( == 0)
            goto INSN_1835CB566
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_1835CB566:

		if ( == 0)
            goto INSN_1835CB61F
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean7 == False)
            goto INSN_1835CB5EF
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean8 = .TryAdd()

		INSN_1835CB5EF:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_1835CB61F:

		if ( == 0)
            goto INSN_1835CBB6E
        endif
		System.Int32 26 = 26

		[instruction error - managed method being called is null]
		System.Int32 27 = 27

		[instruction error - managed method being called is null]
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean8) //(Boolean value)

		netBuffer.Write(boolean8) //(Boolean value)

		netBuffer.Write(boolean8) //(Boolean value)

		netBuffer.Write(boolean8) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (boolean8 == False)
            goto INSN_1835CB6DC
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1835CB6DC:

		if (boolean8 == False)
            goto INSN_1835CB91A
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local28 > health_MaxRecoveryHealth)
            goto INSN_1835CB6FA
        endif

		if (health_MaxRecoveryHealth <= 0x47C35000)
            goto INSN_1835CB8AB
        endif

		INSN_1835CB6FA:
		System.Object[] local160 = new System.Object[4]

		if (local160 == 0)
            goto INSN_1835CB755
        endif

		if (local160 == 0)
            goto INSN_1835CBF05
        endif

		INSN_1835CB755:
		local160[0] = local160
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local160 == 0)
            goto INSN_1835CB7AB
        endif

		if (local160 == 0)
            goto INSN_1835CBF31
        endif

		INSN_1835CB7AB:
		local160[1] = local160

		if (local164 == 0)
            goto INSN_1835CB7FD
        endif

		if (local164 == 0)
            goto INSN_1835CBF51
        endif

		INSN_1835CB7FD:
		local160[2] = local164

		if (local164 == 0)
            goto INSN_1835CB84F
        endif

		if (local164 == 0)
            goto INSN_1835CBF71
        endif

		INSN_1835CB84F:
		local160[3] = local164

		System.String string4 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local160) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_1835CB8AB:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1835CB8BE
        endif

		if (health_MaxRecoveryHealth3 <= 0x47C35000)
            goto INSN_1835CB8C1
        endif

		INSN_1835CB8BE:

		INSN_1835CB8C1:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_1835CB8D5
        endif

		if (local28 <= 0x47C35000)
            goto INSN_1835CB8D9
        endif

		INSN_1835CB8D5:

		INSN_1835CB8D9:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local28, local28, 0x47C35000, local173) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835CB91A:

		if (boolean8 == False)
            goto INSN_1835CB930
        endif

		netBuffer.Write(local28) //(Double source)

		INSN_1835CB930:

		if (boolean8 == False)
            goto INSN_1835CBB6E
        endif
		System.Single health_Value = this.Health_Value

		if (local28 > health_Value)
            goto INSN_1835CB94E
        endif

		if (health_Value <= 0x47C35000)
            goto INSN_1835CBAFF
        endif

		INSN_1835CB94E:
		System.Object[] local176 = new System.Object[4]

		if (local176 == 0)
            goto INSN_1835CB9A9
        endif

		if (local176 == 0)
            goto INSN_1835CBF91
        endif

		INSN_1835CB9A9:
		local176[0] = local176
		System.Single health_Value2 = this.Health_Value

		if (local176 == 0)
            goto INSN_1835CB9FF
        endif

		if (local176 == 0)
            goto INSN_1835CBFB7
        endif

		INSN_1835CB9FF:
		local176[1] = local176

		if (local180 == 0)
            goto INSN_1835CBA51
        endif

		if (local180 == 0)
            goto INSN_1835CBFD7
        endif

		INSN_1835CBA51:
		local176[2] = local180

		if (local180 == 0)
            goto INSN_1835CBAA3
        endif

		if (local180 == 0)
            goto INSN_1835CBFF7
        endif

		INSN_1835CBAA3:
		local176[3] = local180

		System.String string5 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local176) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_1835CBAFF:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string5 != 0)
            goto INSN_1835CBB12
        endif

		if (health_Value3 <= 0x47C35000)
            goto INSN_1835CBB15
        endif

		INSN_1835CBB12:

		INSN_1835CBB15:

		[instruction error - managed method being called is null]

		if (string5 != 0)
            goto INSN_1835CBB29
        endif

		if (local28 <= 0x47C35000)
            goto INSN_1835CBB2D
        endif

		INSN_1835CBB29:

		INSN_1835CBB2D:

		INSN_1835CBB6E:

		if ( == 0)
            goto INSN_1835CBB85
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_1835CBB85:

		if ( == 0)
            goto INSN_1835CBCC3
        endif
		System.Int32 31 = 31

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

		[instruction error - managed method being called is null]
		System.Int32 33 = 33

		[instruction error - managed method being called is null]
		System.Int32 34 = 34

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_1835CBC32
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_1835CBC32:

		if (string5 == 0)
            goto INSN_1835CBC59
        endif

		netBuffer.Write()
		System.Single single2 = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single2) //(Single source)

		INSN_1835CBC59:

		if (string5 == 0)
            goto INSN_1835CBC7A
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_1835CBC7A:

		if (string5 == 0)
            goto INSN_1835CBCB3
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_1835CBCB3:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_1835CBCC3:

		if ( == 0)
            goto INSN_1835CBD38
        endif
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_1835CBD38
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean9 = .TryAdd()

		INSN_1835CBD38:

		if ( == 0)
            goto INSN_1835CBD83
        endif
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean9) //(Boolean value)

		if (boolean9 == False)
            goto INSN_1835CBD83
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_1835CBD83:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_aghifcfffi
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ActiveServantMission> buffer_ActiveServantMission, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer> buffer_CastleBuildingAttachedChildrenBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 13 = 13
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local8 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local6, local8, 13) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)
		System.Int32 10 = 10

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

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
		System.Int32 8 = 8

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

		[instruction error - managed method being called is null]

		if (local6 != 0)

		    System.Int32 int32 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    buffer_ActiveServantMission.Clear()

		    if (int32 > 0)

		        System.Int32 int322 = netBuffer.ReadInt32()
		        ulong local38 = 0

		        System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local38, 100000, 1) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)

		        System.Double double = netBuffer.ReadDouble()

		        System.Int32 int323 = netBuffer.ReadInt32()

		        ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		        ProjectM.Network.NetworkId networkId4 = data.NetworkId

		        [instruction error - managed method being called is null]

		        .AddOrUpdateBufferWeakRef()

		        System.Int32 int324 = networkId3.Add(networkId4) //(T elem)
		        local34 += 1
		    endif
            

		    if ( == 0)
                goto INSN_1835CA1C4
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_1835CA107
            endif

		    System.Byte byte = netBuffer.ReadByte()
		    this.CastleAreaConnection_CastleAreaIndex = byte

		    INSN_1835CA107:

		    if (boolean2 == False)
                goto INSN_1835CA16C
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId5

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835CA16C:

		    if (boolean3 == False)
                goto INSN_1835CA1B4
            endif
		    ulong local74 = 0
		    System.Int32 40 = 40

		    System.Int32 int325 = netBuffer.ReadRangedInteger(local74, 40) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId = int325
		    ulong local77 = 0
		    System.Int32 40 = 40

		    System.Int32 int326 = netBuffer.ReadRangedInteger(local77, 40) //(Int32 min, Int32 max)
		    this. = int326
		    ulong local80 = 0
		    System.Int32 2 = 2

		    System.Int32 int327 = netBuffer.ReadRangedInteger(local80, 2) //(Int32 min, Int32 max)
		    this.CastleAreaConnection_ChunkId.SceneType = int327

		    INSN_1835CA1B4:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4

		    INSN_1835CA1C4:

		    if ( == 0)
                goto INSN_1835CA2A7
            endif

		    System.Int32 int328 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local89 = 0

		    if (int328 <= 0)
                goto INSN_1835CA2A7
            endif

		    ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int329 = .Add(networkId6) //(T elem)
		    local89 += 1

		    INSN_1835CA2A7:

		    if ( == 0)
                goto INSN_1835CA387
            endif

		    System.Int32 int3210 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local101 = 0

		    if (int3210 <= 0)
                goto INSN_1835CA387
            endif

		    ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int3211 = .Add(networkId7) //(T elem)
		    local101 += 1

		    INSN_1835CA387:

		    if ( == 0)
                goto INSN_1835CA3F6
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_1835CA3F6
            endif

		    ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId8

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835CA3F6:

		    if ( == 0)
                goto INSN_1835CA41B
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_1835CA41B
            endif

		    System.Double double2 = netBuffer.ReadDouble()

		    INSN_1835CA41B:

		    if ( == 0)
                goto INSN_1835CA430
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean7

		    INSN_1835CA430:

		    if ( == 0)
                goto INSN_1835CA4DE
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()
		    this.EditableTileModel_CanRepair = boolean9

		    if (boolean8 == False)
                goto INSN_1835CA4B4
            endif

		    ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EditableTileModel_CurrentEditor = networkId9

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835CA4B4:

		    System.Boolean boolean10 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsDismantling = boolean10

		    System.Boolean boolean11 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsEdited = boolean11

		    System.Boolean boolean12 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsRepairing = boolean12

		    INSN_1835CA4DE:

		    if ( == 0)
                goto INSN_1835CA5FE
            endif

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    System.Boolean boolean17 = netBuffer.ReadBoolean()
		    this.Health_IsDead = boolean17

		    if (boolean13 == False)
                goto INSN_1835CA55A
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.Health_MaxHealth._Identifier = _Identifier

		    INSN_1835CA55A:

		    if (boolean14 == False)
                goto INSN_1835CA5A1
            endif
		    ulong local152 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local152, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_MaxRecoveryHealth = single3

		    INSN_1835CA5A1:

		    if (boolean15 == False)
                goto INSN_1835CA5B6
            endif

		    System.Double double3 = netBuffer.ReadDouble()

		    INSN_1835CA5B6:

		    if ( == 0)
                goto INSN_1835CA5FE
            endif
		    ulong local157 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local157, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_Value = single4

		    INSN_1835CA5FE:

		    if ( == 0)
                goto INSN_1835CA61C
            endif

		    System.Boolean boolean18 = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean18

		    INSN_1835CA61C:

		    if ( == 0)
                goto INSN_1835CA6FE
            endif

		    System.Boolean boolean19 = netBuffer.ReadBoolean()
		    boolean13 = boolean19

		    System.Boolean boolean20 = netBuffer.ReadBoolean()
		    boolean14 = boolean20

		    System.Boolean boolean21 = netBuffer.ReadBoolean()
		    boolean15 = boolean21

		    System.Boolean boolean22 = netBuffer.ReadBoolean()

		    if (boolean13 == False)
                goto INSN_1835CA670
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single5

		    INSN_1835CA670:

		    if (boolean14 == False)
                goto INSN_1835CA695
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single7

		    INSN_1835CA695:

		    if (boolean15 == False)
                goto INSN_1835CA6AF
            endif
		    ulong local176 = 0
		    System.Int32 3 = 3

		    System.Int32 int3212 = netBuffer.ReadRangedInteger(local176, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int3212

		    INSN_1835CA6AF:

		    if ( == 0)
                goto INSN_1835CA6F0
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant159

		    INSN_1835CA6F0:

		    System.Boolean boolean23 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean23

		    INSN_1835CA6FE:

		    if ( == 0)
                goto INSN_1835CA775
            endif

		    System.Boolean boolean24 = netBuffer.ReadBoolean()

		    if (boolean24 == False)
                goto INSN_1835CA775
            endif

		    ProjectM.Network.NetworkId networkId10 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId10

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835CA775:

		    if ( == 0)
                goto INSN_1835CA7C1
            endif

		    System.Boolean boolean25 = netBuffer.ReadBoolean()

		    if (boolean25 == False)
                goto INSN_1835CA7C1
            endif
		    ulong local192 = 0

		    System.Int32 int3213 = netBuffer.ReadRangedInteger(local192, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int3213

		    INSN_1835CA7C1:
		    return


