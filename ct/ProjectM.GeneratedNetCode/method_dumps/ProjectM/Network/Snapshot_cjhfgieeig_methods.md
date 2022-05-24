Type: Snapshot_cjhfgieeig


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjhfgieeig
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local5 = 0
		System.Int32 63 = 63
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local7 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local9 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local9, 15) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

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
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		if (item != 0)
		    System.Int32 15 = 15

		    [instruction error - managed method being called is null]
		    System.Int32 16 = 16

		    [instruction error - managed method being called is null]
		    System.Int32 17 = 17

		    [instruction error - managed method being called is null]
		    System.Int32 18 = 18

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		        System.Int32 1 = 1

		        System.Int32 int32 = netBuffer.WriteRangedInteger()
		    endif
            

		    if (item == 0)
                goto INSN_184F221DB
            endif
		    ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F221DB:

		    if (item == 0)
                goto INSN_184F22227
            endif
		    ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184F22227:

		    if (item == 0)
                goto INSN_184F22247
            endif
		    System.Int32 2 = 2

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_184F22247:
		endif
        
		System.Int32 21 = 21

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()
		System.Boolean aiMove_Shared_HasNextWaypoint = this.AiMove_Shared_HasNextWaypoint

		netBuffer.Write(aiMove_Shared_HasNextWaypoint) //(Boolean value)
		System.Boolean aiMove_Shared_HasWaypoint = this.AiMove_Shared_HasWaypoint

		netBuffer.Write(aiMove_Shared_HasWaypoint) //(Boolean value)

		if (item == 0)
            goto INSN_184F22678
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_184F2247C
        endif
		System.Object[] local58 = new System.Object[4]

		if (local58 == 0)
            goto INSN_184F2232A
        endif

		if (local58 == 0)
            goto INSN_184F23F1E
        endif

		INSN_184F2232A:
		local58[0] = local58
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184F22379
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184F23F3E
        endif

		INSN_184F22379:
		local58[1] = aiMove_Shared_NextWaypoint2

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184F223C9
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184F23F5E
        endif

		INSN_184F223C9:
		local58[2] = aiMove_Shared_NextWaypoint2

		if (0x3200 == 0)
            goto INSN_184F2241A
        endif

		if (0x3200 == 0)
            goto INSN_184F23F7E
        endif

		INSN_184F2241A:
		local58[3] = 0x3200

		System.String string = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local58) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_184F2247C:
		ulong local67 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local67, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_184F22655
        endif
		System.Object[] local70 = new System.Object[4]

		if (local70 == 0)
            goto INSN_184F22503
        endif

		if (local70 == 0)
            goto INSN_184F23F9E
        endif

		INSN_184F22503:
		local70[0] = local70
		System.Int32 int325 = this.AiMove_Shared_NextWaypoint.y

		if (int325 == 0)
            goto INSN_184F22552
        endif

		if (int325 == 0)
            goto INSN_184F23FBE
        endif

		INSN_184F22552:
		local70[1] = int325

		if (int325 == 0)
            goto INSN_184F225A2
        endif

		if (int325 == 0)
            goto INSN_184F23FDE
        endif

		INSN_184F225A2:
		local70[2] = int325

		if (0x3200 == 0)
            goto INSN_184F225F3
        endif

		if (0x3200 == 0)
            goto INSN_184F23FFE
        endif

		INSN_184F225F3:
		local70[3] = 0x3200

		System.String string2 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local70) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Int32 int326 = this.AiMove_Shared_NextWaypoint.y

		INSN_184F22655:
		ulong local79 = 0

		System.Int32 int327 = netBuffer.WriteRangedInteger(local79, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_184F22678:

		if (item == 0)
            goto INSN_184F22A33
        endif
		Unity.Mathematics.int2 aiMove_Shared_Waypoint = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint <= 0x3200)
            goto INSN_184F22837
        endif
		System.Object[] local82 = new System.Object[4]

		if (local82 == 0)
            goto INSN_184F226E5
        endif

		if (local82 == 0)
            goto INSN_184F2401E
        endif

		INSN_184F226E5:
		local82[0] = local82
		Unity.Mathematics.int2 aiMove_Shared_Waypoint2 = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_184F22734
        endif

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_184F2404A
        endif

		INSN_184F22734:
		local82[1] = aiMove_Shared_Waypoint2

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_184F22784
        endif

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_184F2406A
        endif

		INSN_184F22784:
		local82[2] = aiMove_Shared_Waypoint2

		if (0x3200 == 0)
            goto INSN_184F227D5
        endif

		if (0x3200 == 0)
            goto INSN_184F2408A
        endif

		INSN_184F227D5:
		local82[3] = 0x3200

		System.String string3 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local82) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_Waypoint3 = this.AiMove_Shared_Waypoint

		INSN_184F22837:
		ulong local91 = 0

		System.Int32 int328 = netBuffer.WriteRangedInteger(local91, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int329 = this.AiMove_Shared_Waypoint.y

		if (int329 <= 0x3200)
            goto INSN_184F22A10
        endif
		System.Object[] local94 = new System.Object[4]

		if (local94 == 0)
            goto INSN_184F228BE
        endif

		if (local94 == 0)
            goto INSN_184F240AA
        endif

		INSN_184F228BE:
		local94[0] = local94
		System.Int32 int3210 = this.AiMove_Shared_Waypoint.y

		if (int3210 == 0)
            goto INSN_184F2290D
        endif

		if (int3210 == 0)
            goto INSN_184F240CA
        endif

		INSN_184F2290D:
		local94[1] = int3210

		if (int3210 == 0)
            goto INSN_184F2295D
        endif

		if (int3210 == 0)
            goto INSN_184F240EA
        endif

		INSN_184F2295D:
		local94[2] = int3210

		if (0x3200 == 0)
            goto INSN_184F229AE
        endif

		if (0x3200 == 0)
            goto INSN_184F2410A
        endif

		INSN_184F229AE:
		local94[3] = 0x3200

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local94) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Int32 int3211 = this.AiMove_Shared_Waypoint.y

		INSN_184F22A10:
		ulong local103 = 0

		System.Int32 int3212 = netBuffer.WriteRangedInteger(local103, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_184F22A33:

		if (item == 0)
            goto INSN_184F22C00
        endif
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

		[instruction error - managed method being called is null]
		System.Int32 26 = 26

		[instruction error - managed method being called is null]
		System.Int32 27 = 27

		[instruction error - managed method being called is null]
		System.Int32 28 = 28

		[instruction error - managed method being called is null]
		System.Int32 29 = 29

		[instruction error - managed method being called is null]
		System.Int32 30 = 30

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_184F22B6A
        endif
		System.Single _Value = this.DynamicCollision_AgainstPlayers_HardnessThreshold._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_184F22B6A:

		if (int3212 == 0)
            goto INSN_184F22B7F
        endif
		System.Single _Value2 = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		netBuffer.Write(_Value2) //(Single source)

		INSN_184F22B7F:

		if (int3212 == 0)
            goto INSN_184F22B94
        endif
		System.Single _Value3 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		netBuffer.Write(_Value3) //(Single source)

		INSN_184F22B94:

		if (int3212 == 0)
            goto INSN_184F22BA9
        endif
		System.Single _Value4 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		netBuffer.Write(_Value4) //(Single source)

		INSN_184F22BA9:
		System.Single _Value5 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		netBuffer.Write(_Value5) //(Single source)
		System.Single _Value6 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		netBuffer.Write(_Value6) //(Single source)
		System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)
		System.Boolean _Value7 = this.DynamicCollision_IsActive._Value

		netBuffer.Write(_Value7) //(Boolean value)

		INSN_184F22C00:
		ulong local137 = 0
		System.Int32 32 = 32

		[instruction error - managed method being called is null]
		System.Int32 33 = 33

		[instruction error - managed method being called is null]
		System.Int32 34 = 34

		[instruction error - managed method being called is null]
		System.Int32 35 = 35

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (int3212 == 0)
            goto INSN_184F22CCB
        endif
		System.Single _Value8 = this.Health_MaxHealth._Value

		netBuffer.Write(_Value8) //(Single source)

		INSN_184F22CCB:

		if (int3212 == 0)
            goto INSN_184F22F0B
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local137 > health_MaxRecoveryHealth)
            goto INSN_184F22CF4
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184F22E9C
        endif

		INSN_184F22CF4:
		System.Object[] local151 = new System.Object[4]

		if (local151 == 0)
            goto INSN_184F22D48
        endif

		if (local151 == 0)
            goto INSN_184F2412A
        endif

		INSN_184F22D48:
		local151[0] = local151

		if (local151 == 0)
            goto INSN_184F22D9E
        endif

		if (local151 == 0)
            goto INSN_184F24156
        endif

		INSN_184F22D9E:
		local151[1] = local151

		if (local151 == 0)
            goto INSN_184F22DEE
        endif

		if (local151 == 0)
            goto INSN_184F24176
        endif

		INSN_184F22DEE:
		local151[2] = local151

		if (local151 == 0)
            goto INSN_184F22E3E
        endif

		if (local151 == 0)
            goto INSN_184F24196
        endif

		INSN_184F22E3E:
		local151[3] = local151

		System.String string5 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local151) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_184F22E9C:
		local153 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string5 != 0)
            goto INSN_184F22EB0
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_184F22EB4
        endif

		INSN_184F22EB0:

		INSN_184F22EB4:

		[instruction error - managed method being called is null]

		if (string5 != 0)
            goto INSN_184F22EC7
        endif

		if (local137 <= 100000)
            goto INSN_184F22ECA
        endif

		INSN_184F22EC7:
		ulong local160 = 0

		INSN_184F22ECA:
		ulong local162 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local160, local162, 100000, local163) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F22F0B:

		if (int3212 == 0)
            goto INSN_184F22F23
        endif

		netBuffer.Write(local160) //(Double source)

		INSN_184F22F23:

		if (int3212 == 0)
            goto INSN_184F2315A
        endif
		System.Single health_Value = this.Health_Value

		if (local137 > health_Value)
            goto INSN_184F22F43
        endif

		if (health_Value <= 100000)
            goto INSN_184F230EB
        endif

		INSN_184F22F43:
		System.Object[] local166 = new System.Object[4]

		if (local166 == 0)
            goto INSN_184F22F97
        endif

		if (local166 == 0)
            goto INSN_184F241B6
        endif

		INSN_184F22F97:
		local166[0] = local166

		if (local166 == 0)
            goto INSN_184F22FED
        endif

		if (local166 == 0)
            goto INSN_184F241DC
        endif

		INSN_184F22FED:
		local166[1] = local166

		if (local166 == 0)
            goto INSN_184F2303D
        endif

		if (local166 == 0)
            goto INSN_184F241FC
        endif

		INSN_184F2303D:
		local166[2] = local166

		if (local166 == 0)
            goto INSN_184F2308D
        endif

		if (local166 == 0)
            goto INSN_184F2421C
        endif

		INSN_184F2308D:
		local166[3] = local166

		System.String string6 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local166) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_184F230EB:
		local168 = health_Value2

		[instruction error - managed method being called is null]

		if (string6 != 0)
            goto INSN_184F230FF
        endif

		if (health_Value2 <= 100000)
            goto INSN_184F23103
        endif

		INSN_184F230FF:

		INSN_184F23103:

		[instruction error - managed method being called is null]

		if (string6 != 0)
            goto INSN_184F23116
        endif

		if (local137 <= 100000)
            goto INSN_184F23119
        endif

		INSN_184F23116:
		ulong local175 = 0

		INSN_184F23119:
		ulong local177 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local175, local177, 100000, local178) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F2315A:
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string6 == 0)
            goto INSN_184F23197
        endif
		System.Boolean _Value9 = this.Height_DisableCorrection._Value

		netBuffer.Write(_Value9) //(Boolean value)

		INSN_184F23197:
		System.Int32 37 = 37



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjhfgieeig
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 15 = 15
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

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
		System.Int32 10 = 10

		[instruction error - managed method being called is null]
		System.Int32 11 = 11

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    if (boolean != False)
		        ulong local31 = 0
		        System.Int32 1 = 1

		        System.Int32 int32 = netBuffer.ReadRangedInteger(local31, 1) //(Int32 min, Int32 max)
		        this.AggroConsumer_AggroReason = int32
		    endif
            

		    if (boolean2 == False)
                goto INSN_184F2134E
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AggroConsumer_AggroTarget = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F2134E:

		    if (boolean3 == False)
                goto INSN_184F213AE
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AggroConsumer_AlertTarget = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F213AE:

		    if (boolean4 == False)
                goto INSN_184F213C8
            endif
		    ulong local44 = 0
		    System.Int32 2 = 2

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local44, 2) //(Int32 min, Int32 max)
		    this.AggroConsumer_DeaggroReason = int322

		    INSN_184F213C8:
		endif
        

		if ( == 0)
            goto INSN_184F21472
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean7

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean8

		if (boolean5 == False)
            goto INSN_184F2143F
        endif
		ulong local55 = 0

		System.Int32 int323 = netBuffer.ReadRangedInteger(local55, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int323
		ulong local58 = 0

		System.Int32 int324 = netBuffer.ReadRangedInteger(local58, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int324

		INSN_184F2143F:

		if (boolean6 == False)
            goto INSN_184F21472
        endif
		ulong local61 = 0

		System.Int32 int325 = netBuffer.ReadRangedInteger(local61, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int325
		ulong local64 = 0

		System.Int32 int326 = netBuffer.ReadRangedInteger(local64, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int326

		INSN_184F21472:

		if (local3 == 0)
            goto INSN_184F21634
        endif

		System.Boolean boolean9 = netBuffer.ReadBoolean()
		boolean5 = boolean9

		System.Boolean boolean10 = netBuffer.ReadBoolean()
		boolean6 = boolean10

		System.Boolean boolean11 = netBuffer.ReadBoolean()

		System.Boolean boolean12 = netBuffer.ReadBoolean()

		System.Boolean boolean13 = netBuffer.ReadBoolean()

		System.Boolean boolean14 = netBuffer.ReadBoolean()

		System.Boolean boolean15 = netBuffer.ReadBoolean()

		System.Boolean boolean16 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184F21513
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier

		INSN_184F21513:

		if (boolean6 == False)
            goto INSN_184F21542
        endif

		System.Single single2 = netBuffer.ReadFloat()
		single = single2

		ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier2

		INSN_184F21542:

		if (boolean11 == False)
            goto INSN_184F21571
        endif

		System.Single single3 = netBuffer.ReadFloat()
		single = single3

		ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single3) //(Single value)
		System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier3

		INSN_184F21571:

		if (boolean12 == False)
            goto INSN_184F215A0
        endif

		System.Single single4 = netBuffer.ReadFloat()
		single = single4

		ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single4) //(Single value)
		System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier4

		INSN_184F215A0:

		if ( == 0)
            goto INSN_184F215D0
        endif

		System.Single single5 = netBuffer.ReadFloat()
		single = single5

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier5

		INSN_184F215D0:

		if ( == 0)
            goto INSN_184F21600
        endif

		System.Single single6 = netBuffer.ReadFloat()
		single = single6

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier6

		INSN_184F21600:

		if ( == 0)
            goto INSN_184F21616
        endif

		System.Single single7 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single7

		INSN_184F21616:

		if ( == 0)
            goto INSN_184F21634
        endif

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean17) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool

		INSN_184F21634:

		if ( == 0)
            goto INSN_184F21767
        endif

		System.Boolean boolean18 = netBuffer.ReadBoolean()
		boolean5 = boolean18

		System.Boolean boolean19 = netBuffer.ReadBoolean()
		boolean6 = boolean19

		System.Boolean boolean20 = netBuffer.ReadBoolean()
		boolean11 = boolean20

		System.Boolean boolean21 = netBuffer.ReadBoolean()
		boolean12 = boolean21

		System.Boolean boolean22 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean22

		if (boolean5 == False)
            goto INSN_184F216B3
        endif

		System.Single single8 = netBuffer.ReadFloat()
		single = single8

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.Health_MaxHealth._Identifier = _Identifier7

		INSN_184F216B3:

		if (boolean6 == False)
            goto INSN_184F21701
        endif
		ulong local133 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local133, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single9

		INSN_184F21701:

		if (boolean11 == False)
            goto INSN_184F21719
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_184F21719:

		if (boolean12 == False)
            goto INSN_184F21767
        endif
		ulong local138 = 0

		System.Single single10 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local138, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single10

		INSN_184F21767:

		if ( == 0)
            goto INSN_184F21796
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184F21796
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean24) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool2

		INSN_184F21796:

		if ( == 0)
            goto INSN_184F217C5
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_184F217C5
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean26) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool3

		INSN_184F217C5:

		if ( == 0)
            goto INSN_184F21824
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean5 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean6 = boolean28

		if (boolean5 == False)
            goto INSN_184F21804
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean29) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool4

		INSN_184F21804:

		if (boolean6 == False)
            goto INSN_184F21824
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean30) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool5

		INSN_184F21824:

		if ( == 0)
            goto INSN_184F21898
        endif

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean5 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		boolean6 = boolean32

		if (boolean5 == False)
            goto INSN_184F21863
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean33) //(Boolean value)
		this.Movement_CanMove = modifiableBool6

		INSN_184F21863:

		if (boolean6 == False)
            goto INSN_184F21898
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.Movement_Speed._Identifier = _Identifier8

		INSN_184F21898:

		if ( == 0)
            goto INSN_184F21A56
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()
		boolean5 = boolean34

		System.Boolean boolean35 = netBuffer.ReadBoolean()
		boolean6 = boolean35

		System.Boolean boolean36 = netBuffer.ReadBoolean()
		boolean11 = boolean36

		System.Boolean boolean37 = netBuffer.ReadBoolean()
		boolean12 = boolean37

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184F21909
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184F21909:

		if (boolean6 == False)
            goto INSN_184F2195E
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double2
		this.NetworkInterpolated_Shared_Movement.y = single11

		INSN_184F2195E:

		if (boolean11 == False)
            goto INSN_184F219AC
        endif
		ulong local194 = 0

		System.Single single12 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local194, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single12

		INSN_184F219AC:

		if (boolean12 == False)
            goto INSN_184F219D7
        endif

		System.Single single13 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single13

		System.Single single14 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single14

		INSN_184F219D7:

		if ( == 0)
            goto INSN_184F21A19
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant118

		INSN_184F21A19:

		if ( == 0)
            goto INSN_184F21A45
        endif

		System.Single single15 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single15

		System.Single single16 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single16

		INSN_184F21A45:

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean40

		INSN_184F21A56:

		if ( == 0)
            goto INSN_184F21AFB
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean5 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean6 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean11 = boolean43

		if (boolean5 == False)
            goto INSN_184F21AA7
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean44) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool7

		INSN_184F21AA7:

		if (boolean6 == False)
            goto INSN_184F21AC7
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean45) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool8

		INSN_184F21AC7:

		if (boolean11 == False)
            goto INSN_184F21AFB
        endif

		System.Int32 int327 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int327.
		this.Stealthable_StealthBushId._Identifier = int327

		INSN_184F21AFB:

		if ( == 0)
            goto INSN_184F21CAF
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()
		boolean5 = boolean46

		System.Boolean boolean47 = netBuffer.ReadBoolean()
		boolean6 = boolean47

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		boolean11 = boolean48

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		boolean12 = boolean49

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184F21BAA
        endif
		ulong local239 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local239) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single16
		this.TargetDirection_AimDirection.z = local194

		INSN_184F21BAA:

		if (boolean6 == False)
            goto INSN_184F21BCA
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean52) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool9

		INSN_184F21BCA:

		if (boolean11 == False)
            goto INSN_184F21C15
        endif
		ulong local245 = 0
		ulong local246 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local246, 5000, local245) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single17

		INSN_184F21C15:

		if (boolean12 == False)
            goto INSN_184F21C6A
        endif
		ulong local250 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local250) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single17
		this.TargetDirection_Direction.z = local246

		INSN_184F21C6A:

		if (boolean50 == False)
            goto INSN_184F21C8A
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean53) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool10

		INSN_184F21C8A:

		if ( == 0)
            goto INSN_184F21CAB
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool11

		INSN_184F21CAB:

		INSN_184F21CAF:

		if ( == 0)
            goto INSN_184F21D2B
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		if (boolean55 == False)
            goto INSN_184F21D2B
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId3
		  = boolean50.

		System.Char char = System.Convert.ToChar({'528' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_184F21D2B:

		if ( == 0)
            goto INSN_184F21D5E
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()

		if (boolean56 == False)
            goto INSN_184F21D5E
        endif
		ulong local270 = 0

		System.Int32 int328 = netBuffer.ReadRangedInteger(local270, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int328

		INSN_184F21D5E:

		if ( == 0)
            goto INSN_184F21D8C
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		if (boolean57 == False)
            goto INSN_184F21D8C
        endif
		ulong local275 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local275, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int329

		INSN_184F21D8C:

		if ( == 0)
            goto INSN_184F21E00
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean5 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_184F21DCB
        endif

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean60) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool12

		INSN_184F21DCB:

		if (boolean59 == False)
            goto INSN_184F21E00
        endif

		System.Single single18 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.Vision_Range._Identifier = _Identifier9

		INSN_184F21E00:
		return


