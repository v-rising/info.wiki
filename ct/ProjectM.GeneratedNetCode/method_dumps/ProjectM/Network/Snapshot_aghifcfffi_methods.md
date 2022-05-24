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
            goto INSN_184D4E04E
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
            goto INSN_184D4DC05
        endif

		netBuffer.Write()

		INSN_184D4DC05:

		if (item == 0)
            goto INSN_184D4DC52
        endif
		ProjectM.Network.NetworkId castleAreaConnection_CastleAreaParentTileModel = this.CastleAreaConnection_CastleAreaParentTileModel

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleAreaConnection_CastleAreaParentTileModel) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean4 = .TryAdd()

		INSN_184D4DC52:

		if (item == 0)
            goto INSN_184D4E03E
        endif
		ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId = this.CastleAreaConnection_ChunkId

		if (castleAreaConnection_ChunkId <= 40)
            goto INSN_184D4DE23
        endif
		System.Object[] local73 = new System.Object[4]

		if (local73 == 0)
            goto INSN_184D4DCCB
        endif

		if (local73 == 0)
            goto INSN_184D4EB2F
        endif

		INSN_184D4DCCB:
		local73[0] = local73
		ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId2 = this.CastleAreaConnection_ChunkId

		if (castleAreaConnection_ChunkId2 == 0)
            goto INSN_184D4DD1D
        endif

		if (castleAreaConnection_ChunkId2 == 0)
            goto INSN_184D4EB95
        endif

		INSN_184D4DD1D:
		local73[1] = castleAreaConnection_ChunkId2
		ulong local76 = 0

		if (local77 == 0)
            goto INSN_184D4DD6F
        endif

		if (local77 == 0)
            goto INSN_184D4EBB5
        endif

		INSN_184D4DD6F:
		local73[2] = local77

		if (local79 == 0)
            goto INSN_184D4DDC2
        endif

		if (local79 == 0)
            goto INSN_184D4EBD5
        endif

		INSN_184D4DDC2:
		local73[3] = local79

		System.String string2 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local73) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		ProjectM.Terrain.ChunkSceneId castleAreaConnection_ChunkId3 = this.CastleAreaConnection_ChunkId

		INSN_184D4DE23:
		ulong local84 = 0
		ulong local85 = 0

		System.Int32 int32 = netBuffer.WriteRangedInteger(local85, 40, 40) //(Int32 min, Int32 max, Int32 value)
		  = this.

		if (int32 <= 40)
            goto INSN_184D4E008
        endif
		System.Object[] local87 = new System.Object[4]

		if (local87 == 0)
            goto INSN_184D4DEB3
        endif

		if (local87 == 0)
            goto INSN_184D4EBF5
        endif

		INSN_184D4DEB3:
		local87[0] = local87
		  = this.

		if (local87 == 0)
            goto INSN_184D4DF05
        endif

		if (local87 == 0)
            goto INSN_184D4EC15
        endif

		INSN_184D4DF05:
		local87[1] = local87

		if (local89 == 0)
            goto INSN_184D4DF54
        endif

		if (local89 == 0)
            goto INSN_184D4EC35
        endif

		INSN_184D4DF54:
		local87[2] = local89

		if (local91 == 0)
            goto INSN_184D4DFA7
        endif

		if (local91 == 0)
            goto INSN_184D4EC55
        endif

		INSN_184D4DFA7:
		local87[3] = local91

		System.String string3 = System.String.Format("Synced Integer '(int)CastleAreaConnection_ChunkId.Coordinate.ChunkCoordinate.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local87) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		  = this.

		INSN_184D4E008:
		ulong local95 = 0

		System.Int32 int322 = netBuffer.WriteRangedInteger(local95, 40, 40) //(Int32 min, Int32 max, Int32 value)
		System.Int32 2 = 2

		System.Int32 int323 = netBuffer.WriteRangedInteger()

		INSN_184D4E03E:
		System.Boolean castleAreaConnection_FromChunk = this.CastleAreaConnection_FromChunk

		netBuffer.Write(castleAreaConnection_FromChunk) //(Boolean value)

		INSN_184D4E04E:

		if (item == 0)
            goto INSN_184D4E130
        endif

		System.Int32 length4 = .Length

		netBuffer.Write(length4) //(Int32 source)
		ulong local105 = 0

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_184D4E130
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer item3 = .Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean5 = .TryAdd()
		local105 += 1

		System.Int32 length6 = .Length

		INSN_184D4E130:

		if ( == 0)
            goto INSN_184D4E20C
        endif

		System.Int32 length7 = .Length

		netBuffer.Write(length7) //(Int32 source)
		ulong local116 = 0

		System.Int32 length8 = netBuffer.Length

		if (length8 <= 0)
            goto INSN_184D4E20C
        endif

		ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer item4 = netBuffer.Item

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean6 = .TryAdd()
		local116 += 1

		System.Int32 length9 = .Length

		INSN_184D4E20C:

		if ( == 0)
            goto INSN_184D4E281
        endif
		System.Int32 17 = 17

		[instruction error - managed method being called is null]

		netBuffer.Write(length9) //(Boolean value)

		if (length9 == 0)
            goto INSN_184D4E281
        endif
		ProjectM.Network.NetworkId castleHeartConnection_CastleHeartEntity = this.CastleHeartConnection_CastleHeartEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, castleHeartConnection_CastleHeartEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_184D4E281:

		if ( == 0)
            goto INSN_184D4E2BF
        endif
		System.Int32 18 = 18

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)

		if (boolean7 == False)
            goto INSN_184D4E2BF
        endif

		netBuffer.Write(boolean7) //(Double source)

		INSN_184D4E2BF:

		if ( == 0)
            goto INSN_184D4E2D6
        endif
		System.Boolean dismantleDestroyData_WasDismantled = this.DismantleDestroyData_WasDismantled

		netBuffer.Write(dismantleDestroyData_WasDismantled) //(Boolean value)

		INSN_184D4E2D6:

		if ( == 0)
            goto INSN_184D4E38F
        endif
		System.Int32 21 = 21

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)
		System.Boolean editableTileModel_CanRepair = this.EditableTileModel_CanRepair

		netBuffer.Write(editableTileModel_CanRepair) //(Boolean value)

		if (boolean7 == False)
            goto INSN_184D4E35F
        endif
		ProjectM.Network.NetworkId editableTileModel_CurrentEditor = this.EditableTileModel_CurrentEditor

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, editableTileModel_CurrentEditor) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean8 = .TryAdd()

		INSN_184D4E35F:
		System.Boolean editableTileModel_IsDismantling = this.EditableTileModel_IsDismantling

		netBuffer.Write(editableTileModel_IsDismantling) //(Boolean value)
		System.Boolean editableTileModel_IsEdited = this.EditableTileModel_IsEdited

		netBuffer.Write(editableTileModel_IsEdited) //(Boolean value)
		System.Boolean editableTileModel_IsRepairing = this.EditableTileModel_IsRepairing

		netBuffer.Write(editableTileModel_IsRepairing) //(Boolean value)

		INSN_184D4E38F:

		if ( == 0)
            goto INSN_184D4E8DE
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
            goto INSN_184D4E44C
        endif
		System.Single _Value = this.Health_MaxHealth._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184D4E44C:

		if (boolean8 == False)
            goto INSN_184D4E68A
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local28 > health_MaxRecoveryHealth)
            goto INSN_184D4E46A
        endif

		if (health_MaxRecoveryHealth <= 0x47C35000)
            goto INSN_184D4E61B
        endif

		INSN_184D4E46A:
		System.Object[] local160 = new System.Object[4]

		if (local160 == 0)
            goto INSN_184D4E4C5
        endif

		if (local160 == 0)
            goto INSN_184D4EC75
        endif

		INSN_184D4E4C5:
		local160[0] = local160
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local160 == 0)
            goto INSN_184D4E51B
        endif

		if (local160 == 0)
            goto INSN_184D4ECA1
        endif

		INSN_184D4E51B:
		local160[1] = local160

		if (local164 == 0)
            goto INSN_184D4E56D
        endif

		if (local164 == 0)
            goto INSN_184D4ECC1
        endif

		INSN_184D4E56D:
		local160[2] = local164

		if (local164 == 0)
            goto INSN_184D4E5BF
        endif

		if (local164 == 0)
            goto INSN_184D4ECE1
        endif

		INSN_184D4E5BF:
		local160[3] = local164

		System.String string4 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local160) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184D4E61B:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184D4E62E
        endif

		if (health_MaxRecoveryHealth3 <= 0x47C35000)
            goto INSN_184D4E631
        endif

		INSN_184D4E62E:

		INSN_184D4E631:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184D4E645
        endif

		if (local28 <= 0x47C35000)
            goto INSN_184D4E649
        endif

		INSN_184D4E645:

		INSN_184D4E649:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local28, local28, 0x47C35000, local173) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184D4E68A:

		if (boolean8 == False)
            goto INSN_184D4E6A0
        endif

		netBuffer.Write(local28) //(Double source)

		INSN_184D4E6A0:

		if (boolean8 == False)
            goto INSN_184D4E8DE
        endif
		System.Single health_Value = this.Health_Value

		if (local28 > health_Value)
            goto INSN_184D4E6BE
        endif

		if (health_Value <= 0x47C35000)
            goto INSN_184D4E86F
        endif

		INSN_184D4E6BE:
		System.Object[] local176 = new System.Object[4]

		if (local176 == 0)
            goto INSN_184D4E719
        endif

		if (local176 == 0)
            goto INSN_184D4ED01
        endif

		INSN_184D4E719:
		local176[0] = local176
		System.Single health_Value2 = this.Health_Value

		if (local176 == 0)
            goto INSN_184D4E76F
        endif

		if (local176 == 0)
            goto INSN_184D4ED27
        endif

		INSN_184D4E76F:
		local176[1] = local176

		if (local180 == 0)
            goto INSN_184D4E7C1
        endif

		if (local180 == 0)
            goto INSN_184D4ED47
        endif

		INSN_184D4E7C1:
		local176[2] = local180

		if (local180 == 0)
            goto INSN_184D4E813
        endif

		if (local180 == 0)
            goto INSN_184D4ED67
        endif

		INSN_184D4E813:
		local176[3] = local180

		System.String string5 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local176) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184D4E86F:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string5 != 0)
            goto INSN_184D4E882
        endif

		if (health_Value3 <= 0x47C35000)
            goto INSN_184D4E885
        endif

		INSN_184D4E882:

		INSN_184D4E885:

		[instruction error - managed method being called is null]

		if (string5 != 0)
            goto INSN_184D4E899
        endif

		if (local28 <= 0x47C35000)
            goto INSN_184D4E89D
        endif

		INSN_184D4E899:

		INSN_184D4E89D:

		INSN_184D4E8DE:

		if ( == 0)
            goto INSN_184D4E8F5
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_184D4E8F5:

		if ( == 0)
            goto INSN_184D4EA33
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
            goto INSN_184D4E9A2
        endif
		System.Single staticTransformCompatible_NonStaticTransform_Height = this.StaticTransformCompatible_NonStaticTransform_Height

		netBuffer.Write(staticTransformCompatible_NonStaticTransform_Height) //(Single source)

		INSN_184D4E9A2:

		if (string5 == 0)
            goto INSN_184D4E9C9
        endif

		netBuffer.Write()
		System.Single single2 = this.StaticTransformCompatible_NonStaticTransform_Pos.y

		netBuffer.Write(single2) //(Single source)

		INSN_184D4E9C9:

		if (string5 == 0)
            goto INSN_184D4E9EA
        endif
		System.Int32 3 = 3

		System.Int32 int324 = netBuffer.WriteRangedInteger()

		INSN_184D4E9EA:

		if (string5 == 0)
            goto INSN_184D4EA23
        endif

		ProjectM.Network.NetworkSync.WriteRelativeStaticTransformIndex()

		INSN_184D4EA23:
		System.Boolean staticTransformCompatible_UseStaticTransform = this.StaticTransformCompatible_UseStaticTransform

		netBuffer.Write(staticTransformCompatible_UseStaticTransform) //(Boolean value)

		INSN_184D4EA33:

		if ( == 0)
            goto INSN_184D4EAA8
        endif
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write(int324) //(Boolean value)

		if (int324 == 0)
            goto INSN_184D4EAA8
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean9 = .TryAdd()

		INSN_184D4EAA8:

		if ( == 0)
            goto INSN_184D4EAF3
        endif
		System.Int32 37 = 37

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean9) //(Boolean value)

		if (boolean9 == False)
            goto INSN_184D4EAF3
        endif

		System.Int32 int325 = netBuffer.WriteRangedInteger()

		INSN_184D4EAF3:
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
                goto INSN_184D4CF34
            endif

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    if (boolean == False)
                goto INSN_184D4CE77
            endif

		    System.Byte byte = netBuffer.ReadByte()
		    this.CastleAreaConnection_CastleAreaIndex = byte

		    INSN_184D4CE77:

		    if (boolean2 == False)
                goto INSN_184D4CEDC
            endif

		    ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleAreaConnection_CastleAreaParentTileModel = networkId5

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D4CEDC:

		    if (boolean3 == False)
                goto INSN_184D4CF24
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

		    INSN_184D4CF24:

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.CastleAreaConnection_FromChunk = boolean4

		    INSN_184D4CF34:

		    if ( == 0)
                goto INSN_184D4D017
            endif

		    System.Int32 int328 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local89 = 0

		    if (int328 <= 0)
                goto INSN_184D4D017
            endif

		    ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int329 = .Add(networkId6) //(T elem)
		    local89 += 1

		    INSN_184D4D017:

		    if ( == 0)
                goto INSN_184D4D0F7
            endif

		    System.Int32 int3210 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]

		    .SetBufferLength()

		    .Clear()
		    ulong local101 = 0

		    if (int3210 <= 0)
                goto INSN_184D4D0F7
            endif

		    ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		    [instruction error - managed method being called is null]

		    .AddOrUpdateBufferWeakRef()

		    System.Int32 int3211 = .Add(networkId7) //(T elem)
		    local101 += 1

		    INSN_184D4D0F7:

		    if ( == 0)
                goto INSN_184D4D166
            endif

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    if (boolean5 == False)
                goto INSN_184D4D166
            endif

		    ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.CastleHeartConnection_CastleHeartEntity = networkId8

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D4D166:

		    if ( == 0)
                goto INSN_184D4D18B
            endif

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    if (boolean6 == False)
                goto INSN_184D4D18B
            endif

		    System.Double double2 = netBuffer.ReadDouble()

		    INSN_184D4D18B:

		    if ( == 0)
                goto INSN_184D4D1A0
            endif

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.DismantleDestroyData_WasDismantled = boolean7

		    INSN_184D4D1A0:

		    if ( == 0)
                goto INSN_184D4D24E
            endif

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()
		    this.EditableTileModel_CanRepair = boolean9

		    if (boolean8 == False)
                goto INSN_184D4D224
            endif

		    ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.EditableTileModel_CurrentEditor = networkId9

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D4D224:

		    System.Boolean boolean10 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsDismantling = boolean10

		    System.Boolean boolean11 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsEdited = boolean11

		    System.Boolean boolean12 = netBuffer.ReadBoolean()
		    this.EditableTileModel_IsRepairing = boolean12

		    INSN_184D4D24E:

		    if ( == 0)
                goto INSN_184D4D36E
            endif

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    System.Boolean boolean17 = netBuffer.ReadBoolean()
		    this.Health_IsDead = boolean17

		    if (boolean13 == False)
                goto INSN_184D4D2CA
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.Health_MaxHealth._Identifier = _Identifier

		    INSN_184D4D2CA:

		    if (boolean14 == False)
                goto INSN_184D4D311
            endif
		    ulong local152 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local152, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_MaxRecoveryHealth = single3

		    INSN_184D4D311:

		    if (boolean15 == False)
                goto INSN_184D4D326
            endif

		    System.Double double3 = netBuffer.ReadDouble()

		    INSN_184D4D326:

		    if ( == 0)
                goto INSN_184D4D36E
            endif
		    ulong local157 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local157, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.Health_Value = single4

		    INSN_184D4D36E:

		    if ( == 0)
                goto INSN_184D4D38C
            endif

		    System.Boolean boolean18 = netBuffer.ReadBoolean()
		    this.InteractedUpon_Interacting = boolean18

		    INSN_184D4D38C:

		    if ( == 0)
                goto INSN_184D4D46E
            endif

		    System.Boolean boolean19 = netBuffer.ReadBoolean()
		    boolean13 = boolean19

		    System.Boolean boolean20 = netBuffer.ReadBoolean()
		    boolean14 = boolean20

		    System.Boolean boolean21 = netBuffer.ReadBoolean()
		    boolean15 = boolean21

		    System.Boolean boolean22 = netBuffer.ReadBoolean()

		    if (boolean13 == False)
                goto INSN_184D4D3E0
            endif

		    System.Single single5 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Height = single5

		    INSN_184D4D3E0:

		    if (boolean14 == False)
                goto INSN_184D4D405
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos = single6

		    System.Single single7 = netBuffer.ReadFloat()
		    this.StaticTransformCompatible_NonStaticTransform_Pos.y = single7

		    INSN_184D4D405:

		    if (boolean15 == False)
                goto INSN_184D4D41F
            endif
		    ulong local176 = 0
		    System.Int32 3 = 3

		    System.Int32 int3212 = netBuffer.ReadRangedInteger(local176, 3) //(Int32 min, Int32 max)
		    this.StaticTransformCompatible_NonStaticTransform_Rotation = int3212

		    INSN_184D4D41F:

		    if ( == 0)
                goto INSN_184D4D460
            endif

		    ProjectM.StaticTransformIndex staticTransformIndex = ProjectM.Network.NetworkSync.ReadRelativeStaticTransformIndex()
		    this.StaticTransformCompatible_StaticTransform = constant159

		    INSN_184D4D460:

		    System.Boolean boolean23 = netBuffer.ReadBoolean()
		    this.StaticTransformCompatible_UseStaticTransform = boolean23

		    INSN_184D4D46E:

		    if ( == 0)
                goto INSN_184D4D4E5
            endif

		    System.Boolean boolean24 = netBuffer.ReadBoolean()

		    if (boolean24 == False)
                goto INSN_184D4D4E5
            endif

		    ProjectM.Network.NetworkId networkId10 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.Team_Value = networkId10

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184D4D4E5:

		    if ( == 0)
                goto INSN_184D4D531
            endif

		    System.Boolean boolean25 = netBuffer.ReadBoolean()

		    if (boolean25 == False)
                goto INSN_184D4D531
            endif
		    ulong local192 = 0

		    System.Int32 int3213 = netBuffer.ReadRangedInteger(local192, 255) //(Int32 min, Int32 max)
		    this.TileModel_DisabledTileTypes = int3213

		    INSN_184D4D531:
		    return


