Type: Snapshot_acjjbjckbif


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acjjbjckbif
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 89 = 89
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 21) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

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
		ulong local33 = 0

		if (item != 0)
		    System.Int32 21 = 21

		    [instruction error - managed method being called is null]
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
                goto INSN_184F32A5B
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F32A5B:

		    if (item == 0)
                goto INSN_184F32AA7
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184F32AA7:

		    if (item == 0)
                goto INSN_184F32ABC
            endif

		    netBuffer.Write()

		    INSN_184F32ABC:

		    if ( == 0)
                goto INSN_184F32CFB
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local33 > abilityBar_Shared_CastTime)
                goto INSN_184F32AE3
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_184F32C8B
            endif

		    INSN_184F32AE3:
		    System.Object[] local77 = new System.Object[4]

		    if (local77 == 0)
                goto INSN_184F32B37
            endif

		    if (local77 == 0)
                goto INSN_184F35531
            endif

		    INSN_184F32B37:
		    local77[0] = local77
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local77 == 0)
                goto INSN_184F32B8C
            endif

		    if (local77 == 0)
                goto INSN_184F35551
            endif

		    INSN_184F32B8C:
		    local77[1] = local77

		    if (local81 == 0)
                goto INSN_184F32BDE
            endif

		    if (local81 == 0)
                goto INSN_184F35571
            endif

		    INSN_184F32BDE:
		    local77[2] = local81

		    if (local81 == 0)
                goto INSN_184F32C30
            endif

		    if (local81 == 0)
                goto INSN_184F35591
            endif

		    INSN_184F32C30:
		    local77[3] = local81

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local77) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_184F32C8B:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F32C9F
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_184F32CA3
            endif

		    INSN_184F32C9F:

		    INSN_184F32CA3:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F32CB6
            endif

		    if (local33 <= 10)
                goto INSN_184F32CB9
            endif

		    INSN_184F32CB6:
		    ulong local89 = 0

		    INSN_184F32CB9:
		    ulong local90 = 0
		    ulong local91 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local89, local91, 10, local92) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F32CFB:
		    ulong local93 = 0

		    if ( == 0)
                goto INSN_184F32D14
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_184F32D14:

		    if ( == 0)
                goto INSN_184F32F46
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local33 > abilityBar_Shared_GlobalCooldown)
                goto INSN_184F32D33
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_184F32EDB
            endif

		    INSN_184F32D33:
		    System.Object[] local97 = new System.Object[4]

		    if (local97 == 0)
                goto INSN_184F32D87
            endif

		    if (local97 == 0)
                goto INSN_184F355B7
            endif

		    INSN_184F32D87:
		    local97[0] = local97
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local97 == 0)
                goto INSN_184F32DDC
            endif

		    if (local97 == 0)
                goto INSN_184F355D7
            endif

		    INSN_184F32DDC:
		    local97[1] = local97

		    if (local101 == 0)
                goto INSN_184F32E2E
            endif

		    if (local101 == 0)
                goto INSN_184F355F7
            endif

		    INSN_184F32E2E:
		    local97[2] = local101

		    if (local101 == 0)
                goto INSN_184F32E80
            endif

		    if (local101 == 0)
                goto INSN_184F35617
            endif

		    INSN_184F32E80:
		    local97[3] = local101

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local97) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_184F32EDB:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184F32EEF
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_184F32EF3
            endif

		    INSN_184F32EEF:

		    INSN_184F32EF3:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184F32F06
            endif

		    if (local33 <= 10)
                goto INSN_184F32F09
            endif

		    INSN_184F32F06:
		    ulong local109 = 0

		    INSN_184F32F09:
		    ulong local110 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local109, local110, 10, local111) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F32F46:

		    if ( == 0)
                goto INSN_184F32F5A
            endif

		    netBuffer.Write()

		    INSN_184F32F5A:

		    if ( == 0)
                goto INSN_184F32F6E
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_184F32F6E:

		    if ( == 0)
                goto INSN_184F3319F
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local33 > abilityBar_Shared_PostCastTime)
                goto INSN_184F32F8C
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_184F33134
            endif

		    INSN_184F32F8C:
		    System.Object[] local117 = new System.Object[4]

		    if (local117 == 0)
                goto INSN_184F32FE0
            endif

		    if (local117 == 0)
                goto INSN_184F35637
            endif

		    INSN_184F32FE0:
		    local117[0] = local117
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local117 == 0)
                goto INSN_184F33035
            endif

		    if (local117 == 0)
                goto INSN_184F3565D
            endif

		    INSN_184F33035:
		    local117[1] = local117

		    if (local121 == 0)
                goto INSN_184F33087
            endif

		    if (local121 == 0)
                goto INSN_184F3567D
            endif

		    INSN_184F33087:
		    local117[2] = local121

		    if (local121 == 0)
                goto INSN_184F330D9
            endif

		    if (local121 == 0)
                goto INSN_184F3569D
            endif

		    INSN_184F330D9:
		    local117[3] = local121

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local117) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_184F33134:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184F33148
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_184F3314C
            endif

		    INSN_184F33148:

		    INSN_184F3314C:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184F3315F
            endif

		    if (local33 <= 10)
                goto INSN_184F33162
            endif

		    INSN_184F3315F:
		    ulong local129 = 0

		    INSN_184F33162:
		    ulong local130 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local129, local130, 10, local131) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F3319F:

		    if ( == 0)
                goto INSN_184F331EC
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184F331EC:

		    if ( == 0)
                goto INSN_184F33200
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_184F33200:

		    if ( == 0)
                goto INSN_184F33214
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_184F33214:

		    if ( == 0)
                goto INSN_184F3322A
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_184F3322A:

		    if ( == 0)
                goto INSN_184F33241
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_184F33241:

		    if ( == 0)
                goto INSN_184F33258
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_184F33258:
		endif
        

		if ( == 0)
            goto INSN_184F33367
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184F33367
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_184F33367:

		if (item == 0)
            goto INSN_184F334DF
        endif
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]
		System.Int32 39 = 39

		[instruction error - managed method being called is null]
		System.Int32 40 = 40

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184F3341D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184F3341D:

		if (length3 == 0)
            goto INSN_184F33469
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184F33469:

		if (length3 == 0)
            goto INSN_184F334BB
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_184F334BB:

		if (length3 == 0)
            goto INSN_184F334DF
        endif
		ulong local175 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_184F334DF:
		ulong local178 = 0

		if ( == 0)
            goto INSN_184F33CF1
        endif
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		System.Int32 44 = 44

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
            goto INSN_184F33926
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_184F33726
        endif
		System.Object[] local188 = new System.Object[4]

		if (local188 == 0)
            goto INSN_184F335CB
        endif

		if (local188 == 0)
            goto INSN_184F356C3
        endif

		INSN_184F335CB:
		local188[0] = local188
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184F3361F
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184F356E3
        endif

		INSN_184F3361F:
		local188[1] = aiMove_Shared_NextWaypoint2

		if (local191 == 0)
            goto INSN_184F3366E
        endif

		if (local191 == 0)
            goto INSN_184F35703
        endif

		INSN_184F3366E:
		local188[2] = local191

		if (local193 == 0)
            goto INSN_184F336C1
        endif

		if (local193 == 0)
            goto INSN_184F35723
        endif

		INSN_184F336C1:
		local188[3] = local193

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local188) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_184F33726:
		ulong local198 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local198, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_184F33907
        endif
		System.Object[] local201 = new System.Object[4]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_acjjbjckbif
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 21 = 21
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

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
                goto INSN_184F3137B
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F3137B:

		    if (boolean3 == False)
                goto INSN_184F313DC
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local74 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F313DC:
		    ulong local75 = 0

		    if (boolean4 == False)
                goto INSN_184F313F4
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184F313F4:

		    if ( == 0)
                goto INSN_184F3143F
            endif
		    ulong local78 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local78, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_184F3143F:

		    if ( == 0)
                goto INSN_184F3146F
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_184F3146F:

		    if ( == 0)
                goto INSN_184F314B2
            endif
		    ulong local85 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local85, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_184F314B2:

		    if ( == 0)
                goto INSN_184F314C6
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_184F314C6:

		    if ( == 0)
                goto INSN_184F314F5
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_184F314F5:

		    if ( == 0)
                goto INSN_184F31538
            endif
		    ulong local92 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local92, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_184F31538:

		    if ( == 0)
                goto INSN_184F31595
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F31595:

		    if ( == 0)
                goto INSN_184F315A9
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_184F315A9:

		    if ( == 0)
                goto INSN_184F315BD
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_184F315BD:

		    if ( == 0)
                goto INSN_184F315ED
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_184F315ED:

		    if ( == 0)
                goto INSN_184F3161D
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_184F3161D:

		    if ( == 0)
                goto INSN_184F3164D
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_184F3164D:
		endif
        

		if ( == 0)
            goto INSN_184F31754
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_184F31754
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local126 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local126) //(T elem)
		local5 += 1

		INSN_184F31754:

		if ( == 0)
            goto INSN_184F3188D
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184F317AD
        endif
		ulong local138 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local138, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_184F317AD:

		if (boolean20 == False)
            goto INSN_184F3180D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F3180D:

		if (boolean21 == False)
            goto INSN_184F31870
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184F31870:

		if (boolean22 == False)
            goto INSN_184F3188D
        endif
		ulong local151 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local151, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_184F3188D:

		if ( == 0)
            goto INSN_184F31944
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_184F3190B
        endif
		ulong local162 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local162, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local165 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local165, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_184F3190B:

		if (boolean24 == False)
            goto INSN_184F31944
        endif
		ulong local168 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local168, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local171 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local171, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_184F31944:

		if ( == 0)
            goto INSN_184F31B31
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean23 = boolean27

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean24 = boolean28

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean21 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean22 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184F319EC
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_184F319EC:

		if (boolean24 == False)
            goto INSN_184F31A21
        endif

		System.Single single9 = netBuffer.ReadFloat()
		single8 = single9

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_184F31A21:

		if (boolean21 == False)
            goto INSN_184F31A56
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single8 = single10

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_184F31A56:

		if (boolean22 == False)
            goto INSN_184F31A8B
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single8 = single11

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_184F31A8B:

		if ( == 0)
            goto INSN_184F31AC1
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single8 = single12

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_184F31AC1:

		if ( == 0)
            goto INSN_184F31AF7
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single8 = single13

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_184F31AF7:

		if ( == 0)
            goto INSN_184F31B10
        endif

		System.Single single14 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single14

		INSN_184F31B10:

		if ( == 0)
            goto INSN_184F31B31
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean35) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_184F31B31:

		if ( == 0)
            goto INSN_184F31B74
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		if (boolean36 == False)
            goto INSN_184F31B74
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_184F31B74:

		if ( == 0)
            goto INSN_184F31CAB
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()
		boolean23 = boolean37

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean24 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean21 = boolean39

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean22 = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean41

		if (boolean23 == False)
            goto INSN_184F31BF9
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single8 = single15

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_184F31BF9:

		if (boolean24 == False)
            goto INSN_184F31C4A
        endif
		ulong local246 = 0

		System.Single single16 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local246, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single16

		INSN_184F31C4A:

		if (boolean21 == False)
            goto INSN_184F31C62
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184F31C62:

		if (boolean22 == False)
            goto INSN_184F31CAB
        endif
		ulong local251 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local251, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single17

		INSN_184F31CAB:

		if ( == 0)
            goto INSN_184F31CE2
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()

		if (boolean42 == False)
            goto INSN_184F31CE2
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean43) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_184F31CE2:

		if ( == 0)
            goto INSN_184F31D07
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		if (boolean44 == False)
            goto INSN_184F31D07
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_184F31D07:

		if ( == 0)
            goto INSN_184F31D1E
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean45

		INSN_184F31D1E:

		if ( == 0)
            goto INSN_184F31D4D
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_184F31D4D
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean47) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_184F31D4D:

		if ( == 0)
            goto INSN_184F31DAA
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_184F31DAA
        endif
		ulong local273 = 0

		System.Single single18 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local273, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single18

		INSN_184F31DAA:

		if ( == 0)
            goto INSN_184F31E09
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		boolean23 = boolean49

		System.Boolean boolean50 = netBuffer.ReadBoolean()
		boolean24 = boolean50

		if (boolean23 == False)
            goto INSN_184F31DE9
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_184F31DE9:

		if (boolean24 == False)
            goto INSN_184F31E09
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean52) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_184F31E09:

		if ( == 0)
            goto INSN_184F31E7D
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean23 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean24 = boolean54

		if (boolean23 == False)
            goto INSN_184F31E48
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_184F31E48:

		if (boolean24 == False)
            goto INSN_184F31E7D
        endif

		System.Single single19 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_184F31E7D:

		if ( == 0)
            goto INSN_184F3203B
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean23 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean24 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean21 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean22 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184F31EEE
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_184F31EEE:

		if (boolean24 == False)
            goto INSN_184F31F43
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single19

		INSN_184F31F43:

		if (boolean21 == False)
            goto INSN_184F31F91
        endif
		ulong local317 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local317, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single20

		INSN_184F31F91:

		if (boolean22 == False)
            goto INSN_184F31FBC
        endif

		System.Single single21 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single21

		System.Single single22 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single22

		INSN_184F31FBC:

		if ( == 0)
            goto INSN_184F31FFE
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant210

		INSN_184F31FFE:

		if ( == 0)
            goto INSN_184F3202A
        endif

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single23

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single24

		INSN_184F3202A:

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean62

		INSN_184F3203B:

		if ( == 0)
            goto INSN_184F320E0
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean23 = boolean63

		System.Boolean boolean64 = netBuffer.ReadBoolean()
		boolean24 = boolean64

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		boolean21 = boolean65

		if (boolean23 == False)
            goto INSN_184F3208C
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean66) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_184F3208C:

		if (boolean24 == False)
            goto INSN_184F320AC
        endif

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean67) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_184F320AC:

		if (boolean21 == False)
            goto INSN_184F320E0
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.Stealthable_StealthBushId._Identifier = int3214

		INSN_184F320E0:

		if ( == 0)
            goto INSN_184F32290
        endif

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean23 = boolean68

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		boolean24 = boolean69

		System.Boolean boolean70 = netBuffer.ReadBoolean()
		boolean21 = boolean70

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		boolean22 = boolean71

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184F3218E
        endif
		ulong local362 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local362) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single24
		this.TargetDirection_AimDirection.z = local317

		INSN_184F3218E:

		if (boolean24 == False)
            goto INSN_184F321AE
        endif

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean74) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_184F321AE:

		if (boolean21 == False)
            goto INSN_184F321F9
        endif
		ulong local368 = 0
		ulong local369 = 0

		System.Single single25 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local369, 5000, local368) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single25

		INSN_184F321F9:

		if (boolean22 == False)
            goto INSN_184F3224E
        endif
		ulong local373 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local373) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single25
		this.TargetDirection_Direction.z = local369

		INSN_184F3224E:

		if ( == 0)
            goto INSN_184F3226F
        endif

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean75) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_184F3226F:

		if ( == 0)
            goto INSN_184F32290
        endif

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean76) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_184F32290:

		if ( == 0)
            goto INSN_184F32312
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		if (boolean77 == False)
            goto INSN_184F32312
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'168' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_184F32312:

		if ( == 0)
            goto INSN_184F32348
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		if (boolean78 == False)
            goto INSN_184F32348
        endif
		ulong local394 = 0

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local394, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3215

		INSN_184F32348:


