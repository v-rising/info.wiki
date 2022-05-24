Type: Snapshot_cdkiedkibh


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdkiedkibh
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 93 = 93
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 22) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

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
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]
		ulong local34 = 0

		if (item != 0)
		    System.Int32 22 = 22

		    [instruction error - managed method being called is null]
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
		    System.Int32 31 = 31

		    [instruction error - managed method being called is null]
		    System.Int32 32 = 32

		    [instruction error - managed method being called is null]
		    System.Int32 33 = 33

		    [instruction error - managed method being called is null]
		    System.Int32 34 = 34

		    [instruction error - managed method being called is null]
		    System.Int32 35 = 35

		    [instruction error - managed method being called is null]
		    System.Int32 36 = 36

		    [instruction error - managed method being called is null]
		    System.Int32 37 = 37

		    [instruction error - managed method being called is null]

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    if (item != 0)
		          = this.

		        netBuffer.Write()
		    endif
            

		    if (item == 0)
                goto INSN_182B28653
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182B28653:

		    if (item == 0)
                goto INSN_182B2869F
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_182B2869F:

		    if (item == 0)
                goto INSN_182B286B4
            endif

		    netBuffer.Write()

		    INSN_182B286B4:

		    if ( == 0)
                goto INSN_182B288F3
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local34 > abilityBar_Shared_CastTime)
                goto INSN_182B286DB
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_182B28883
            endif

		    INSN_182B286DB:
		    System.Object[] local78 = new System.Object[4]

		    if (local78 == 0)
                goto INSN_182B2872F
            endif

		    if (local78 == 0)
                goto INSN_182B2B1F7
            endif

		    INSN_182B2872F:
		    local78[0] = local78
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local78 == 0)
                goto INSN_182B28784
            endif

		    if (local78 == 0)
                goto INSN_182B2B217
            endif

		    INSN_182B28784:
		    local78[1] = local78

		    if (local82 == 0)
                goto INSN_182B287D6
            endif

		    if (local82 == 0)
                goto INSN_182B2B237
            endif

		    INSN_182B287D6:
		    local78[2] = local82

		    if (local82 == 0)
                goto INSN_182B28828
            endif

		    if (local82 == 0)
                goto INSN_182B2B257
            endif

		    INSN_182B28828:
		    local78[3] = local82

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local78) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_182B28883:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182B28897
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_182B2889B
            endif

		    INSN_182B28897:

		    INSN_182B2889B:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182B288AE
            endif

		    if (local34 <= 10)
                goto INSN_182B288B1
            endif

		    INSN_182B288AE:
		    ulong local90 = 0

		    INSN_182B288B1:
		    ulong local91 = 0
		    ulong local92 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local90, local92, 10, local93) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182B288F3:
		    ulong local94 = 0

		    if ( == 0)
                goto INSN_182B2890D
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_182B2890D:

		    if ( == 0)
                goto INSN_182B28B3F
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local34 > abilityBar_Shared_GlobalCooldown)
                goto INSN_182B2892C
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_182B28AD4
            endif

		    INSN_182B2892C:
		    System.Object[] local98 = new System.Object[4]

		    if (local98 == 0)
                goto INSN_182B28980
            endif

		    if (local98 == 0)
                goto INSN_182B2B27D
            endif

		    INSN_182B28980:
		    local98[0] = local98
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local98 == 0)
                goto INSN_182B289D5
            endif

		    if (local98 == 0)
                goto INSN_182B2B29D
            endif

		    INSN_182B289D5:
		    local98[1] = local98

		    if (local102 == 0)
                goto INSN_182B28A27
            endif

		    if (local102 == 0)
                goto INSN_182B2B2BD
            endif

		    INSN_182B28A27:
		    local98[2] = local102

		    if (local102 == 0)
                goto INSN_182B28A79
            endif

		    if (local102 == 0)
                goto INSN_182B2B2DD
            endif

		    INSN_182B28A79:
		    local98[3] = local102

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local98) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_182B28AD4:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_182B28AE8
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_182B28AEC
            endif

		    INSN_182B28AE8:

		    INSN_182B28AEC:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_182B28AFF
            endif

		    if (local34 <= 10)
                goto INSN_182B28B02
            endif

		    INSN_182B28AFF:
		    ulong local110 = 0

		    INSN_182B28B02:
		    ulong local111 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local110, local111, 10, local112) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182B28B3F:

		    if ( == 0)
                goto INSN_182B28B54
            endif

		    netBuffer.Write()

		    INSN_182B28B54:

		    if ( == 0)
                goto INSN_182B28B69
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_182B28B69:

		    if ( == 0)
                goto INSN_182B28D9B
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local34 > abilityBar_Shared_PostCastTime)
                goto INSN_182B28B88
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_182B28D30
            endif

		    INSN_182B28B88:
		    System.Object[] local118 = new System.Object[4]

		    if (local118 == 0)
                goto INSN_182B28BDC
            endif

		    if (local118 == 0)
                goto INSN_182B2B2FD
            endif

		    INSN_182B28BDC:
		    local118[0] = local118
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local118 == 0)
                goto INSN_182B28C31
            endif

		    if (local118 == 0)
                goto INSN_182B2B323
            endif

		    INSN_182B28C31:
		    local118[1] = local118

		    if (local122 == 0)
                goto INSN_182B28C83
            endif

		    if (local122 == 0)
                goto INSN_182B2B343
            endif

		    INSN_182B28C83:
		    local118[2] = local122

		    if (local122 == 0)
                goto INSN_182B28CD5
            endif

		    if (local122 == 0)
                goto INSN_182B2B363
            endif

		    INSN_182B28CD5:
		    local118[3] = local122

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local118) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_182B28D30:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_182B28D44
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_182B28D48
            endif

		    INSN_182B28D44:

		    INSN_182B28D48:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_182B28D5B
            endif

		    if (local34 <= 10)
                goto INSN_182B28D5E
            endif

		    INSN_182B28D5B:
		    ulong local130 = 0

		    INSN_182B28D5E:
		    ulong local131 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local130, local131, 10, local132) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182B28D9B:

		    if ( == 0)
                goto INSN_182B28DE9
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_182B28DE9:

		    if ( == 0)
                goto INSN_182B28DFE
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_182B28DFE:

		    if ( == 0)
                goto INSN_182B28E13
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_182B28E13:

		    if ( == 0)
                goto INSN_182B28E2A
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_182B28E2A:

		    if ( == 0)
                goto INSN_182B28E41
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_182B28E41:

		    if ( == 0)
                goto INSN_182B28E58
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_182B28E58:
		endif
        

		if ( == 0)
            goto INSN_182B28F67
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_182B28F67
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_182B28F67:

		if (item == 0)
            goto INSN_182B290DF
        endif
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]
		System.Int32 40 = 40

		[instruction error - managed method being called is null]
		System.Int32 41 = 41

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_182B2901D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_182B2901D:

		if (length3 == 0)
            goto INSN_182B29069
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_182B29069:

		if (length3 == 0)
            goto INSN_182B290BB
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_182B290BB:

		if (length3 == 0)
            goto INSN_182B290DF
        endif
		ulong local176 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_182B290DF:
		ulong local179 = 0

		if ( == 0)
            goto INSN_182B298F2
        endif
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		length3 = int322

		netBuffer.Write(int322) //(Boolean value)
		int322 = length3

		netBuffer.Write(int322) //(Boolean value)
		System.Boolean aiMove_Shared_HasNextWaypoint = this.AiMove_Shared_HasNextWaypoint

		netBuffer.Write(aiMove_Shared_HasNextWaypoint) //(Boolean value)
		System.Boolean aiMove_Shared_HasWaypoint = this.AiMove_Shared_HasWaypoint

		netBuffer.Write(aiMove_Shared_HasWaypoint) //(Boolean value)

		if (int322 == 0)
            goto INSN_182B29527
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_182B29327
        endif
		System.Object[] local189 = new System.Object[4]

		if (local189 == 0)
            goto INSN_182B291CC
        endif

		if (local189 == 0)
            goto INSN_182B2B389
        endif

		INSN_182B291CC:
		local189[0] = local189
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_182B29220
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_182B2B3A9
        endif

		INSN_182B29220:
		local189[1] = aiMove_Shared_NextWaypoint2

		if (local192 == 0)
            goto INSN_182B2926F
        endif

		if (local192 == 0)
            goto INSN_182B2B3C9
        endif

		INSN_182B2926F:
		local189[2] = local192

		if (local194 == 0)
            goto INSN_182B292C2
        endif

		if (local194 == 0)
            goto INSN_182B2B3E9
        endif

		INSN_182B292C2:
		local189[3] = local194

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local189) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_182B29327:
		ulong local199 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local199, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cdkiedkibh
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 22 = 22
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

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
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 16 = 16

		[instruction error - managed method being called is null]
		System.Int32 17 = 17

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

		[instruction error - managed method being called is null]
		System.Int32 19 = 19

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]

		if (local4 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()

		    System.Boolean boolean2 = netBuffer.ReadBoolean()

		    System.Boolean boolean3 = netBuffer.ReadBoolean()

		    System.Boolean boolean4 = netBuffer.ReadBoolean()

		    System.Boolean boolean5 = netBuffer.ReadBoolean()

		    System.Boolean boolean6 = netBuffer.ReadBoolean()

		    System.Boolean boolean7 = netBuffer.ReadBoolean()

		    System.Boolean boolean8 = netBuffer.ReadBoolean()

		    System.Boolean boolean9 = netBuffer.ReadBoolean()

		    System.Boolean boolean10 = netBuffer.ReadBoolean()

		    System.Boolean boolean11 = netBuffer.ReadBoolean()

		    System.Boolean boolean12 = netBuffer.ReadBoolean()

		    System.Boolean boolean13 = netBuffer.ReadBoolean()

		    System.Boolean boolean14 = netBuffer.ReadBoolean()

		    System.Boolean boolean15 = netBuffer.ReadBoolean()

		    System.Boolean boolean16 = netBuffer.ReadBoolean()

		    if (boolean != False)

		        System.Boolean boolean17 = netBuffer.ReadBoolean()

		        ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.ForceSet(boolean17) //(Boolean value)
		        this.AbilityBar_Shared_CanCast = modifiableBool
		    endif
            

		    if (boolean2 == False)
                goto INSN_182B26EBE
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182B26EBE:

		    if (boolean3 == False)
                goto INSN_182B26F1F
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local75 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_182B26F1F:
		    ulong local76 = 0

		    if (boolean4 == False)
                goto INSN_182B26F37
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_182B26F37:

		    if ( == 0)
                goto INSN_182B26F82
            endif
		    ulong local79 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local79, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_182B26F82:

		    if ( == 0)
                goto INSN_182B26FB2
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_182B26FB2:

		    if ( == 0)
                goto INSN_182B26FF5
            endif
		    ulong local86 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local86, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_182B26FF5:

		    if ( == 0)
                goto INSN_182B27009
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_182B27009:

		    if ( == 0)
                goto INSN_182B27038
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_182B27038:

		    if ( == 0)
                goto INSN_182B2707B
            endif
		    ulong local93 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local93, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_182B2707B:

		    if ( == 0)
                goto INSN_182B270D8
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182B270D8:

		    if ( == 0)
                goto INSN_182B270EC
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_182B270EC:

		    if ( == 0)
                goto INSN_182B27100
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_182B27100:

		    if ( == 0)
                goto INSN_182B27130
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_182B27130:

		    if ( == 0)
                goto INSN_182B27160
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_182B27160:

		    if ( == 0)
                goto INSN_182B27190
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_182B27190:
		endif
        

		if ( == 0)
            goto INSN_182B27294
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_182B27294
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local127 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local127) //(T elem)
		local5 += 1

		INSN_182B27294:

		if ( == 0)
            goto INSN_182B273CD
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_182B272ED
        endif
		ulong local139 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local139, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_182B272ED:

		if (boolean20 == False)
            goto INSN_182B2734D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182B2734D:

		if (boolean21 == False)
            goto INSN_182B273B0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182B273B0:

		if (boolean22 == False)
            goto INSN_182B273CD
        endif
		ulong local152 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local152, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_182B273CD:

		if ( == 0)
            goto INSN_182B27484
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_182B2744B
        endif
		ulong local163 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local163, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local166 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local166, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_182B2744B:

		if (boolean24 == False)
            goto INSN_182B27484
        endif
		ulong local169 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local169, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local172 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local172, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_182B27484:

		if ( == 0)
            goto INSN_182B2751C
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		if (boolean23 == False)
            goto INSN_182B274F5
        endif
		ulong local178 = 0

		System.Single single8 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local178, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.BloodConsumeSource_BloodQuality = single8

		INSN_182B274F5:

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		this.BloodConsumeSource_CanBeConsumed = boolean29

		if (boolean24 == False)
            goto INSN_182B2751C
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.BloodConsumeSource_UnitBloodType = int3213

		INSN_182B2751C:

		if ( == 0)
            goto INSN_182B27569
        endif

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		if (boolean30 == False)
            goto INSN_182B27569
        endif

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single10

		System.Single single11 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single11

		INSN_182B27569:

		if ( == 0)
            goto INSN_182B27756
        endif

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean23 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		boolean24 = boolean32

		System.Boolean boolean33 = netBuffer.ReadBoolean()
		boolean21 = boolean33

		System.Boolean boolean34 = netBuffer.ReadBoolean()
		boolean22 = boolean34

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_182B27611
        endif

		System.Single single12 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_182B27611:

		if (boolean24 == False)
            goto INSN_182B27646
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single12 = single13

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_182B27646:

		if (boolean21 == False)
            goto INSN_182B2767B
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single12 = single14

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_182B2767B:

		if (boolean22 == False)
            goto INSN_182B276B0
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single12 = single15

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_182B276B0:

		if ( == 0)
            goto INSN_182B276E6
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single12 = single16

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_182B276E6:

		if ( == 0)
            goto INSN_182B2771C
        endif

		System.Single single17 = netBuffer.ReadFloat()
		single12 = single17

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single17) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_182B2771C:

		if ( == 0)
            goto INSN_182B27735
        endif

		System.Single single18 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single18

		INSN_182B27735:

		if ( == 0)
            goto INSN_182B27756
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean39) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_182B27756:

		if ( == 0)
            goto INSN_182B27799
        endif

		System.Boolean boolean40 = netBuffer.ReadBoolean()

		if (boolean40 == False)
            goto INSN_182B27799
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.FactionReference_FactionGuid._Identifier = int3214

		INSN_182B27799:

		if ( == 0)
            goto INSN_182B278D0
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean23 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean24 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean21 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		boolean22 = boolean44

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean45

		if (boolean23 == False)
            goto INSN_182B2781E
        endif

		System.Single single19 = netBuffer.ReadFloat()
		single12 = single19

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_182B2781E:

		if (boolean24 == False)
            goto INSN_182B2786F
        endif
		ulong local266 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local266, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single20

		INSN_182B2786F:

		if (boolean21 == False)
            goto INSN_182B27887
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_182B27887:

		if (boolean22 == False)
            goto INSN_182B278D0
        endif
		ulong local271 = 0

		System.Single single21 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local271, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single21

		INSN_182B278D0:

		if ( == 0)
            goto INSN_182B27907
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_182B27907
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean47) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_182B27907:

		if ( == 0)
            goto INSN_182B2792C
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_182B2792C
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_182B2792C:

		if ( == 0)
            goto INSN_182B27943
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean49

		INSN_182B27943:

		if ( == 0)
            goto INSN_182B27972
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		if (boolean50 == False)
            goto INSN_182B27972
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_182B27972:

		if ( == 0)
            goto INSN_182B279D1
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean23 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean24 = boolean53

		if (boolean23 == False)
            goto INSN_182B279B1
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_182B279B1:

		if (boolean24 == False)
            goto INSN_182B279D1
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_182B279D1:

		if ( == 0)
            goto INSN_182B27A45
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean23 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean24 = boolean57

		if (boolean23 == False)
            goto INSN_182B27A10
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean58) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_182B27A10:

		if (boolean24 == False)
            goto INSN_182B27A45
        endif

		System.Single single22 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single22) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_182B27A45:

		if ( == 0)
            goto INSN_182B27C03
        endif

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean23 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean24 = boolean60

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean21 = boolean61

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		boolean22 = boolean62

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_182B27AB6
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_182B27AB6:

		if (boolean24 == False)
            goto INSN_182B27B0B
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single22

		INSN_182B27B0B:

		if (boolean21 == False)
            goto INSN_182B27B59
        endif
		ulong local332 = 0

		System.Single single23 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local332, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single23

		INSN_182B27B59:

		if (boolean22 == False)
            goto INSN_182B27B84
        endif

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single24

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single25

		INSN_182B27B84:

		if ( == 0)
            goto INSN_182B27BC6
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant214

		INSN_182B27BC6:

		if ( == 0)
            goto INSN_182B27BF2
        endif

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single26

		System.Single single27 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single27

		INSN_182B27BF2:

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean65

		INSN_182B27C03:

		if ( == 0)
            goto INSN_182B27CA8
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean23 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean24 = boolean67

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean21 = boolean68

		if (boolean23 == False)
            goto INSN_182B27C54
        endif

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean69) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_182B27C54:

		if (boolean24 == False)
            goto INSN_182B27C74
        endif

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean70) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_182B27C74:

		if (boolean21 == False)
            goto INSN_182B27CA8
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.Stealthable_StealthBushId._Identifier = int3215

		INSN_182B27CA8:

		if ( == 0)
            goto INSN_182B27E58
        endif

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		boolean23 = boolean71

		System.Boolean boolean72 = netBuffer.ReadBoolean()
		boolean24 = boolean72

		System.Boolean boolean73 = netBuffer.ReadBoolean()
		boolean21 = boolean73

		System.Boolean boolean74 = netBuffer.ReadBoolean()
		boolean22 = boolean74

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_182B27D56
        endif
		ulong local377 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local377) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single27
		this.TargetDirection_AimDirection.z = local332

		INSN_182B27D56:

		if (boolean24 == False)
            goto INSN_182B27D76
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean77) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_182B27D76:

		if (boolean21 == False)
            goto INSN_182B27DC1
        endif
		ulong local383 = 0
		ulong local384 = 0

		System.Single single28 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local384, 5000, local383) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single28

		INSN_182B27DC1:

		if (boolean22 == False)
            goto INSN_182B27E16
        endif
		ulong local388 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local388) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single28
		this.TargetDirection_Direction.z = local384

		INSN_182B27E16:

		if ( == 0)
            goto INSN_182B27E37
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean78) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_182B27E37:

		if ( == 0)
            goto INSN_182B27E58
        endif

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean79) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_182B27E58:

		if ( == 0)
            goto INSN_182B27EDA
        endif

		System.Boolean boolean80 = netBuffer.ReadBoolean()


