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
                goto INSN_183766C6B
            endif
		    ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_183766C6B:

		    if (item == 0)
                goto INSN_183766CB7
            endif
		    ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_183766CB7:

		    if (item == 0)
                goto INSN_183766CD7
            endif
		    System.Int32 2 = 2

		    System.Int32 int322 = netBuffer.WriteRangedInteger()

		    INSN_183766CD7:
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
            goto INSN_183767108
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_183766F0C
        endif
		System.Object[] local58 = new System.Object[4]

		if (local58 == 0)
            goto INSN_183766DBA
        endif

		if (local58 == 0)
            goto INSN_1837689AE
        endif

		INSN_183766DBA:
		local58[0] = local58
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_183766E09
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1837689CE
        endif

		INSN_183766E09:
		local58[1] = aiMove_Shared_NextWaypoint2

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_183766E59
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1837689EE
        endif

		INSN_183766E59:
		local58[2] = aiMove_Shared_NextWaypoint2

		if (0x3200 == 0)
            goto INSN_183766EAA
        endif

		if (0x3200 == 0)
            goto INSN_183768A0E
        endif

		INSN_183766EAA:
		local58[3] = 0x3200

		System.String string = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local58) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_183766F0C:
		ulong local67 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local67, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_1837670E5
        endif
		System.Object[] local70 = new System.Object[4]

		if (local70 == 0)
            goto INSN_183766F93
        endif

		if (local70 == 0)
            goto INSN_183768A2E
        endif

		INSN_183766F93:
		local70[0] = local70
		System.Int32 int325 = this.AiMove_Shared_NextWaypoint.y

		if (int325 == 0)
            goto INSN_183766FE2
        endif

		if (int325 == 0)
            goto INSN_183768A4E
        endif

		INSN_183766FE2:
		local70[1] = int325

		if (int325 == 0)
            goto INSN_183767032
        endif

		if (int325 == 0)
            goto INSN_183768A6E
        endif

		INSN_183767032:
		local70[2] = int325

		if (0x3200 == 0)
            goto INSN_183767083
        endif

		if (0x3200 == 0)
            goto INSN_183768A8E
        endif

		INSN_183767083:
		local70[3] = 0x3200

		System.String string2 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local70) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		System.Int32 int326 = this.AiMove_Shared_NextWaypoint.y

		INSN_1837670E5:
		ulong local79 = 0

		System.Int32 int327 = netBuffer.WriteRangedInteger(local79, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_183767108:

		if (item == 0)
            goto INSN_1837674C3
        endif
		Unity.Mathematics.int2 aiMove_Shared_Waypoint = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint <= 0x3200)
            goto INSN_1837672C7
        endif
		System.Object[] local82 = new System.Object[4]

		if (local82 == 0)
            goto INSN_183767175
        endif

		if (local82 == 0)
            goto INSN_183768AAE
        endif

		INSN_183767175:
		local82[0] = local82
		Unity.Mathematics.int2 aiMove_Shared_Waypoint2 = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_1837671C4
        endif

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_183768ADA
        endif

		INSN_1837671C4:
		local82[1] = aiMove_Shared_Waypoint2

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_183767214
        endif

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_183768AFA
        endif

		INSN_183767214:
		local82[2] = aiMove_Shared_Waypoint2

		if (0x3200 == 0)
            goto INSN_183767265
        endif

		if (0x3200 == 0)
            goto INSN_183768B1A
        endif

		INSN_183767265:
		local82[3] = 0x3200

		System.String string3 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local82) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string3) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_Waypoint3 = this.AiMove_Shared_Waypoint

		INSN_1837672C7:
		ulong local91 = 0

		System.Int32 int328 = netBuffer.WriteRangedInteger(local91, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int329 = this.AiMove_Shared_Waypoint.y

		if (int329 <= 0x3200)
            goto INSN_1837674A0
        endif
		System.Object[] local94 = new System.Object[4]

		if (local94 == 0)
            goto INSN_18376734E
        endif

		if (local94 == 0)
            goto INSN_183768B3A
        endif

		INSN_18376734E:
		local94[0] = local94
		System.Int32 int3210 = this.AiMove_Shared_Waypoint.y

		if (int3210 == 0)
            goto INSN_18376739D
        endif

		if (int3210 == 0)
            goto INSN_183768B5A
        endif

		INSN_18376739D:
		local94[1] = int3210

		if (int3210 == 0)
            goto INSN_1837673ED
        endif

		if (int3210 == 0)
            goto INSN_183768B7A
        endif

		INSN_1837673ED:
		local94[2] = int3210

		if (0x3200 == 0)
            goto INSN_18376743E
        endif

		if (0x3200 == 0)
            goto INSN_183768B9A
        endif

		INSN_18376743E:
		local94[3] = 0x3200

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local94) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Int32 int3211 = this.AiMove_Shared_Waypoint.y

		INSN_1837674A0:
		ulong local103 = 0

		System.Int32 int3212 = netBuffer.WriteRangedInteger(local103, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_1837674C3:

		if (item == 0)
            goto INSN_183767690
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
            goto INSN_1837675FA
        endif
		System.Single _Value = this.DynamicCollision_AgainstPlayers_HardnessThreshold._Value

		netBuffer.Write(_Value) //(Single source)

		INSN_1837675FA:

		if (int3212 == 0)
            goto INSN_18376760F
        endif
		System.Single _Value2 = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		netBuffer.Write(_Value2) //(Single source)

		INSN_18376760F:

		if (int3212 == 0)
            goto INSN_183767624
        endif
		System.Single _Value3 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		netBuffer.Write(_Value3) //(Single source)

		INSN_183767624:

		if (int3212 == 0)
            goto INSN_183767639
        endif
		System.Single _Value4 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		netBuffer.Write(_Value4) //(Single source)

		INSN_183767639:
		System.Single _Value5 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		netBuffer.Write(_Value5) //(Single source)
		System.Single _Value6 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		netBuffer.Write(_Value6) //(Single source)
		System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)
		System.Boolean _Value7 = this.DynamicCollision_IsActive._Value

		netBuffer.Write(_Value7) //(Boolean value)

		INSN_183767690:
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
            goto INSN_18376775B
        endif
		System.Single _Value8 = this.Health_MaxHealth._Value

		netBuffer.Write(_Value8) //(Single source)

		INSN_18376775B:

		if (int3212 == 0)
            goto INSN_18376799B
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local137 > health_MaxRecoveryHealth)
            goto INSN_183767784
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_18376792C
        endif

		INSN_183767784:
		System.Object[] local151 = new System.Object[4]

		if (local151 == 0)
            goto INSN_1837677D8
        endif

		if (local151 == 0)
            goto INSN_183768BBA
        endif

		INSN_1837677D8:
		local151[0] = local151

		if (local151 == 0)
            goto INSN_18376782E
        endif

		if (local151 == 0)
            goto INSN_183768BE6
        endif

		INSN_18376782E:
		local151[1] = local151

		if (local151 == 0)
            goto INSN_18376787E
        endif

		if (local151 == 0)
            goto INSN_183768C06
        endif

		INSN_18376787E:
		local151[2] = local151

		if (local151 == 0)
            goto INSN_1837678CE
        endif

		if (local151 == 0)
            goto INSN_183768C26
        endif

		INSN_1837678CE:
		local151[3] = local151

		System.String string5 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local151) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		INSN_18376792C:
		local153 = health_MaxRecoveryHealth2

		[instruction error - managed method being called is null]

		if (string5 != 0)
            goto INSN_183767940
        endif

		if (health_MaxRecoveryHealth2 <= 100000)
            goto INSN_183767944
        endif

		INSN_183767940:

		INSN_183767944:

		[instruction error - managed method being called is null]

		if (string5 != 0)
            goto INSN_183767957
        endif

		if (local137 <= 100000)
            goto INSN_18376795A
        endif

		INSN_183767957:
		ulong local160 = 0

		INSN_18376795A:
		ulong local162 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local160, local162, 100000, local163) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_18376799B:

		if (int3212 == 0)
            goto INSN_1837679B3
        endif

		netBuffer.Write(local160) //(Double source)

		INSN_1837679B3:

		if (int3212 == 0)
            goto INSN_183767BEA
        endif
		System.Single health_Value = this.Health_Value

		if (local137 > health_Value)
            goto INSN_1837679D3
        endif

		if (health_Value <= 100000)
            goto INSN_183767B7B
        endif

		INSN_1837679D3:
		System.Object[] local166 = new System.Object[4]

		if (local166 == 0)
            goto INSN_183767A27
        endif

		if (local166 == 0)
            goto INSN_183768C46
        endif

		INSN_183767A27:
		local166[0] = local166

		if (local166 == 0)
            goto INSN_183767A7D
        endif

		if (local166 == 0)
            goto INSN_183768C6C
        endif

		INSN_183767A7D:
		local166[1] = local166

		if (local166 == 0)
            goto INSN_183767ACD
        endif

		if (local166 == 0)
            goto INSN_183768C8C
        endif

		INSN_183767ACD:
		local166[2] = local166

		if (local166 == 0)
            goto INSN_183767B1D
        endif

		if (local166 == 0)
            goto INSN_183768CAC
        endif

		INSN_183767B1D:
		local166[3] = local166

		System.String string6 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local166) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)
		System.Single health_Value2 = this.Health_Value

		INSN_183767B7B:
		local168 = health_Value2

		[instruction error - managed method being called is null]

		if (string6 != 0)
            goto INSN_183767B8F
        endif

		if (health_Value2 <= 100000)
            goto INSN_183767B93
        endif

		INSN_183767B8F:

		INSN_183767B93:

		[instruction error - managed method being called is null]

		if (string6 != 0)
            goto INSN_183767BA6
        endif

		if (local137 <= 100000)
            goto INSN_183767BA9
        endif

		INSN_183767BA6:
		ulong local175 = 0

		INSN_183767BA9:
		ulong local177 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local175, local177, 100000, local178) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_183767BEA:
		System.Int32 36 = 36

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string6 == 0)
            goto INSN_183767C27
        endif
		System.Boolean _Value9 = this.Height_DisableCorrection._Value

		netBuffer.Write(_Value9) //(Boolean value)

		INSN_183767C27:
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
                goto INSN_183765DDE
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AggroConsumer_AggroTarget = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183765DDE:

		    if (boolean3 == False)
                goto INSN_183765E3E
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AggroConsumer_AlertTarget = networkId2

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183765E3E:

		    if (boolean4 == False)
                goto INSN_183765E58
            endif
		    ulong local44 = 0
		    System.Int32 2 = 2

		    System.Int32 int322 = netBuffer.ReadRangedInteger(local44, 2) //(Int32 min, Int32 max)
		    this.AggroConsumer_DeaggroReason = int322

		    INSN_183765E58:
		endif
        

		if ( == 0)
            goto INSN_183765F02
        endif

		System.Boolean boolean5 = netBuffer.ReadBoolean()

		System.Boolean boolean6 = netBuffer.ReadBoolean()

		System.Boolean boolean7 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean7

		System.Boolean boolean8 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean8

		if (boolean5 == False)
            goto INSN_183765ECF
        endif
		ulong local55 = 0

		System.Int32 int323 = netBuffer.ReadRangedInteger(local55, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int323
		ulong local58 = 0

		System.Int32 int324 = netBuffer.ReadRangedInteger(local58, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int324

		INSN_183765ECF:

		if (boolean6 == False)
            goto INSN_183765F02
        endif
		ulong local61 = 0

		System.Int32 int325 = netBuffer.ReadRangedInteger(local61, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int325
		ulong local64 = 0

		System.Int32 int326 = netBuffer.ReadRangedInteger(local64, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int326

		INSN_183765F02:

		if (local3 == 0)
            goto INSN_1837660C4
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
            goto INSN_183765FA3
        endif

		System.Single single = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single) //(Single value)
		System.UInt16 _Identifier = modifiableFloat._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier

		INSN_183765FA3:

		if (boolean6 == False)
            goto INSN_183765FD2
        endif

		System.Single single2 = netBuffer.ReadFloat()
		single = single2

		ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier2

		INSN_183765FD2:

		if (boolean11 == False)
            goto INSN_183766001
        endif

		System.Single single3 = netBuffer.ReadFloat()
		single = single3

		ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single3) //(Single value)
		System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier3

		INSN_183766001:

		if (boolean12 == False)
            goto INSN_183766030
        endif

		System.Single single4 = netBuffer.ReadFloat()
		single = single4

		ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single4) //(Single value)
		System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier4

		INSN_183766030:

		if ( == 0)
            goto INSN_183766060
        endif

		System.Single single5 = netBuffer.ReadFloat()
		single = single5

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier5

		INSN_183766060:

		if ( == 0)
            goto INSN_183766090
        endif

		System.Single single6 = netBuffer.ReadFloat()
		single = single6

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier6

		INSN_183766090:

		if ( == 0)
            goto INSN_1837660A6
        endif

		System.Single single7 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single7

		INSN_1837660A6:

		if ( == 0)
            goto INSN_1837660C4
        endif

		System.Boolean boolean17 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean17) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool

		INSN_1837660C4:

		if ( == 0)
            goto INSN_1837661F7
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
            goto INSN_183766143
        endif

		System.Single single8 = netBuffer.ReadFloat()
		single = single8

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.Health_MaxHealth._Identifier = _Identifier7

		INSN_183766143:

		if (boolean6 == False)
            goto INSN_183766191
        endif
		ulong local133 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local133, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single9

		INSN_183766191:

		if (boolean11 == False)
            goto INSN_1837661A9
        endif

		System.Double double = netBuffer.ReadDouble()

		INSN_1837661A9:

		if (boolean12 == False)
            goto INSN_1837661F7
        endif
		ulong local138 = 0

		System.Single single10 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local138, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single10

		INSN_1837661F7:

		if ( == 0)
            goto INSN_183766226
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_183766226
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean24) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool2

		INSN_183766226:

		if ( == 0)
            goto INSN_183766255
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		if (boolean25 == False)
            goto INSN_183766255
        endif

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean26) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool3

		INSN_183766255:

		if ( == 0)
            goto INSN_1837662B4
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean5 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean6 = boolean28

		if (boolean5 == False)
            goto INSN_183766294
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean29) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool4

		INSN_183766294:

		if (boolean6 == False)
            goto INSN_1837662B4
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean30) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool5

		INSN_1837662B4:

		if ( == 0)
            goto INSN_183766328
        endif

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean5 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		boolean6 = boolean32

		if (boolean5 == False)
            goto INSN_1837662F3
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean33) //(Boolean value)
		this.Movement_CanMove = modifiableBool6

		INSN_1837662F3:

		if (boolean6 == False)
            goto INSN_183766328
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.Movement_Speed._Identifier = _Identifier8

		INSN_183766328:

		if ( == 0)
            goto INSN_1837664E6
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
            goto INSN_183766399
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_183766399:

		if (boolean6 == False)
            goto INSN_1837663EE
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double2
		this.NetworkInterpolated_Shared_Movement.y = single11

		INSN_1837663EE:

		if (boolean11 == False)
            goto INSN_18376643C
        endif
		ulong local194 = 0

		System.Single single12 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local194, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single12

		INSN_18376643C:

		if (boolean12 == False)
            goto INSN_183766467
        endif

		System.Single single13 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single13

		System.Single single14 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single14

		INSN_183766467:

		if ( == 0)
            goto INSN_1837664A9
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant118

		INSN_1837664A9:

		if ( == 0)
            goto INSN_1837664D5
        endif

		System.Single single15 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single15

		System.Single single16 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single16

		INSN_1837664D5:

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean40

		INSN_1837664E6:

		if ( == 0)
            goto INSN_18376658B
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean5 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean6 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean11 = boolean43

		if (boolean5 == False)
            goto INSN_183766537
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean44) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool7

		INSN_183766537:

		if (boolean6 == False)
            goto INSN_183766557
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean45) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool8

		INSN_183766557:

		if (boolean11 == False)
            goto INSN_18376658B
        endif

		System.Int32 int327 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int327.
		this.Stealthable_StealthBushId._Identifier = int327

		INSN_18376658B:

		if ( == 0)
            goto INSN_18376673F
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
            goto INSN_18376663A
        endif
		ulong local239 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local239) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single16
		this.TargetDirection_AimDirection.z = local194

		INSN_18376663A:

		if (boolean6 == False)
            goto INSN_18376665A
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean52) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool9

		INSN_18376665A:

		if (boolean11 == False)
            goto INSN_1837666A5
        endif
		ulong local245 = 0
		ulong local246 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local246, 5000, local245) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single17

		INSN_1837666A5:

		if (boolean12 == False)
            goto INSN_1837666FA
        endif
		ulong local250 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local250) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single17
		this.TargetDirection_Direction.z = local246

		INSN_1837666FA:

		if (boolean50 == False)
            goto INSN_18376671A
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean53) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool10

		INSN_18376671A:

		if ( == 0)
            goto INSN_18376673B
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool11

		INSN_18376673B:

		INSN_18376673F:

		if ( == 0)
            goto INSN_1837667BB
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		if (boolean55 == False)
            goto INSN_1837667BB
        endif

		ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId3
		  = boolean50.

		System.Char char = System.Convert.ToChar({'528' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_1837667BB:

		if ( == 0)
            goto INSN_1837667EE
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()

		if (boolean56 == False)
            goto INSN_1837667EE
        endif
		ulong local270 = 0

		System.Int32 int328 = netBuffer.ReadRangedInteger(local270, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int328

		INSN_1837667EE:

		if ( == 0)
            goto INSN_18376681C
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		if (boolean57 == False)
            goto INSN_18376681C
        endif
		ulong local275 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local275, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int329

		INSN_18376681C:

		if ( == 0)
            goto INSN_183766890
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean5 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		if (boolean5 == False)
            goto INSN_18376685B
        endif

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean60) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool12

		INSN_18376685B:

		if (boolean59 == False)
            goto INSN_183766890
        endif

		System.Single single18 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.Vision_Range._Identifier = _Identifier9

		INSN_183766890:
		return


