Type: Snapshot_hiffcedcd


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hiffcedcd
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>& buffer_CastleBuildingAttachToParentsBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 90 = 90
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local11, 22) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 20 = 20

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		System.Int32 21 = 21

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
		ulong local35 = 0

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
                goto INSN_1820B4013
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1820B4013:

		    if (item == 0)
                goto INSN_1820B405F
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1820B405F:

		    if (item == 0)
                goto INSN_1820B4074
            endif

		    netBuffer.Write()

		    INSN_1820B4074:

		    if ( == 0)
                goto INSN_1820B42B3
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local35 > abilityBar_Shared_CastTime)
                goto INSN_1820B409B
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_1820B4243
            endif

		    INSN_1820B409B:
		    System.Object[] local79 = new System.Object[4]

		    if (local79 == 0)
                goto INSN_1820B40EF
            endif

		    if (local79 == 0)
                goto INSN_1820B69DE
            endif

		    INSN_1820B40EF:
		    local79[0] = local79
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local79 == 0)
                goto INSN_1820B4144
            endif

		    if (local79 == 0)
                goto INSN_1820B69FE
            endif

		    INSN_1820B4144:
		    local79[1] = local79

		    if (local83 == 0)
                goto INSN_1820B4196
            endif

		    if (local83 == 0)
                goto INSN_1820B6A1E
            endif

		    INSN_1820B4196:
		    local79[2] = local83

		    if (local83 == 0)
                goto INSN_1820B41E8
            endif

		    if (local83 == 0)
                goto INSN_1820B6A3E
            endif

		    INSN_1820B41E8:
		    local79[3] = local83

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local79) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_1820B4243:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1820B4257
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_1820B425B
            endif

		    INSN_1820B4257:

		    INSN_1820B425B:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1820B426E
            endif

		    if (local35 <= 10)
                goto INSN_1820B4271
            endif

		    INSN_1820B426E:
		    ulong local91 = 0

		    INSN_1820B4271:
		    ulong local92 = 0
		    ulong local93 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local91, local93, 10, local94) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820B42B3:
		    ulong local95 = 0

		    if ( == 0)
                goto INSN_1820B42CD
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1820B42CD:

		    if ( == 0)
                goto INSN_1820B44FF
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local35 > abilityBar_Shared_GlobalCooldown)
                goto INSN_1820B42EC
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_1820B4494
            endif

		    INSN_1820B42EC:
		    System.Object[] local99 = new System.Object[4]

		    if (local99 == 0)
                goto INSN_1820B4340
            endif

		    if (local99 == 0)
                goto INSN_1820B6A64
            endif

		    INSN_1820B4340:
		    local99[0] = local99
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local99 == 0)
                goto INSN_1820B4395
            endif

		    if (local99 == 0)
                goto INSN_1820B6A84
            endif

		    INSN_1820B4395:
		    local99[1] = local99

		    if (local103 == 0)
                goto INSN_1820B43E7
            endif

		    if (local103 == 0)
                goto INSN_1820B6AA4
            endif

		    INSN_1820B43E7:
		    local99[2] = local103

		    if (local103 == 0)
                goto INSN_1820B4439
            endif

		    if (local103 == 0)
                goto INSN_1820B6AC4
            endif

		    INSN_1820B4439:
		    local99[3] = local103

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local99) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_1820B4494:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1820B44A8
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_1820B44AC
            endif

		    INSN_1820B44A8:

		    INSN_1820B44AC:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1820B44BF
            endif

		    if (local35 <= 10)
                goto INSN_1820B44C2
            endif

		    INSN_1820B44BF:
		    ulong local111 = 0

		    INSN_1820B44C2:
		    ulong local112 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local111, local112, 10, local113) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820B44FF:

		    if ( == 0)
                goto INSN_1820B4514
            endif

		    netBuffer.Write()

		    INSN_1820B4514:

		    if ( == 0)
                goto INSN_1820B4529
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_1820B4529:

		    if ( == 0)
                goto INSN_1820B475B
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local35 > abilityBar_Shared_PostCastTime)
                goto INSN_1820B4548
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_1820B46F0
            endif

		    INSN_1820B4548:
		    System.Object[] local119 = new System.Object[4]

		    if (local119 == 0)
                goto INSN_1820B459C
            endif

		    if (local119 == 0)
                goto INSN_1820B6AE4
            endif

		    INSN_1820B459C:
		    local119[0] = local119
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local119 == 0)
                goto INSN_1820B45F1
            endif

		    if (local119 == 0)
                goto INSN_1820B6B0A
            endif

		    INSN_1820B45F1:
		    local119[1] = local119

		    if (local123 == 0)
                goto INSN_1820B4643
            endif

		    if (local123 == 0)
                goto INSN_1820B6B2A
            endif

		    INSN_1820B4643:
		    local119[2] = local123

		    if (local123 == 0)
                goto INSN_1820B4695
            endif

		    if (local123 == 0)
                goto INSN_1820B6B4A
            endif

		    INSN_1820B4695:
		    local119[3] = local123

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local119) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_1820B46F0:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1820B4704
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_1820B4708
            endif

		    INSN_1820B4704:

		    INSN_1820B4708:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1820B471B
            endif

		    if (local35 <= 10)
                goto INSN_1820B471E
            endif

		    INSN_1820B471B:
		    ulong local131 = 0

		    INSN_1820B471E:
		    ulong local132 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local131, local132, 10, local133) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820B475B:

		    if ( == 0)
                goto INSN_1820B47A9
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1820B47A9:

		    if ( == 0)
                goto INSN_1820B47BE
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_1820B47BE:

		    if ( == 0)
                goto INSN_1820B47D3
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_1820B47D3:

		    if ( == 0)
                goto INSN_1820B47EA
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_1820B47EA:

		    if ( == 0)
                goto INSN_1820B4801
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_1820B4801:

		    if ( == 0)
                goto INSN_1820B4818
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_1820B4818:
		endif
        

		if ( == 0)
            goto INSN_1820B4927
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1820B4927
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local7 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_1820B4927:

		if (item == 0)
            goto INSN_1820B4AA0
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
            goto INSN_1820B49DD
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1820B49DD:

		if (length3 == 0)
            goto INSN_1820B4A29
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1820B4A29:

		if (length3 == 0)
            goto INSN_1820B4A7B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1820B4A7B:

		if (length3 == 0)
            goto INSN_1820B4AA0
        endif
		ulong local177 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_1820B4AA0:
		ulong local180 = 0

		if ( == 0)
            goto INSN_1820B52B3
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
            goto INSN_1820B4EE8
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_1820B4CE8
        endif
		System.Object[] local190 = new System.Object[4]

		if (local190 == 0)
            goto INSN_1820B4B8D
        endif

		if (local190 == 0)
            goto INSN_1820B6B70
        endif

		INSN_1820B4B8D:
		local190[0] = local190
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1820B4BE1
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1820B6B90
        endif

		INSN_1820B4BE1:
		local190[1] = aiMove_Shared_NextWaypoint2

		if (local193 == 0)
            goto INSN_1820B4C30
        endif

		if (local193 == 0)
            goto INSN_1820B6BB0
        endif

		INSN_1820B4C30:
		local190[2] = local193

		if (local195 == 0)
            goto INSN_1820B4C83
        endif

		if (local195 == 0)
            goto INSN_1820B6BD0
        endif

		INSN_1820B4C83:
		local190[3] = local195

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local190) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_1820B4CE8:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hiffcedcd
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer> buffer_CastleBuildingAttachToParentsBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 22 = 22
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
		System.Int32 21 = 21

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

		if (local5 != 0)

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
                goto INSN_1820B2826
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820B2826:

		    if (boolean3 == False)
                goto INSN_1820B2887
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local76 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820B2887:
		    ulong local77 = 0

		    if (boolean4 == False)
                goto INSN_1820B289F
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1820B289F:

		    if ( == 0)
                goto INSN_1820B28EA
            endif
		    ulong local80 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local80, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_1820B28EA:

		    if ( == 0)
                goto INSN_1820B291A
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_1820B291A:

		    if ( == 0)
                goto INSN_1820B295D
            endif
		    ulong local87 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local87, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_1820B295D:

		    if ( == 0)
                goto INSN_1820B2971
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_1820B2971:

		    if ( == 0)
                goto INSN_1820B29A0
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_1820B29A0:

		    if ( == 0)
                goto INSN_1820B29E3
            endif
		    ulong local94 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local94, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_1820B29E3:

		    if ( == 0)
                goto INSN_1820B2A40
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820B2A40:

		    if ( == 0)
                goto INSN_1820B2A54
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_1820B2A54:

		    if ( == 0)
                goto INSN_1820B2A68
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_1820B2A68:

		    if ( == 0)
                goto INSN_1820B2A98
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_1820B2A98:

		    if ( == 0)
                goto INSN_1820B2AC8
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_1820B2AC8:

		    if ( == 0)
                goto INSN_1820B2AF8
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_1820B2AF8:
		endif
        

		if ( == 0)
            goto INSN_1820B2C04
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_1820B2C04
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local128 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local128) //(T elem)
		local6 += 1

		INSN_1820B2C04:

		if ( == 0)
            goto INSN_1820B2D3D
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1820B2C5D
        endif
		ulong local140 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local140, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_1820B2C5D:

		if (boolean20 == False)
            goto INSN_1820B2CBD
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820B2CBD:

		if (boolean21 == False)
            goto INSN_1820B2D20
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820B2D20:

		if (boolean22 == False)
            goto INSN_1820B2D3D
        endif
		ulong local153 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local153, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_1820B2D3D:

		if ( == 0)
            goto INSN_1820B2DF4
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_1820B2DBB
        endif
		ulong local164 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local164, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local167 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local167, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_1820B2DBB:

		if (boolean24 == False)
            goto INSN_1820B2DF4
        endif
		ulong local170 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local170, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local173 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local173, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_1820B2DF4:

		if ( == 0)
            goto INSN_1820B2ECB
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local180 = 0

		if (int3213 <= 0)
            goto INSN_1820B2ECB
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3214 = .Add(networkId7) //(T elem)
		local180 += 1

		INSN_1820B2ECB:

		if ( == 0)
            goto INSN_1820B2F18
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_1820B2F18
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single10

		INSN_1820B2F18:

		if ( == 0)
            goto INSN_1820B3105
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		System.Boolean boolean29 = netBuffer.ReadBoolean()

		System.Boolean boolean30 = netBuffer.ReadBoolean()

		System.Boolean boolean31 = netBuffer.ReadBoolean()

		System.Boolean boolean32 = netBuffer.ReadBoolean()

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_1820B2FC0
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_1820B2FC0:

		if (boolean29 == False)
            goto INSN_1820B2FF5
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single11 = single12

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_1820B2FF5:

		if (boolean30 == False)
            goto INSN_1820B302A
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single11 = single13

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_1820B302A:

		if (boolean31 == False)
            goto INSN_1820B305F
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single11 = single14

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_1820B305F:

		if ( == 0)
            goto INSN_1820B3095
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single11 = single15

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_1820B3095:

		if ( == 0)
            goto INSN_1820B30CB
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single11 = single16

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_1820B30CB:

		if ( == 0)
            goto INSN_1820B30E4
        endif

		System.Single single17 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single17

		INSN_1820B30E4:

		if ( == 0)
            goto INSN_1820B3105
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean36) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_1820B3105:

		if ( == 0)
            goto INSN_1820B3148
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		if (boolean37 == False)
            goto INSN_1820B3148
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3215.
		this.FactionReference_FactionGuid._Identifier = int3215

		INSN_1820B3148:

		if ( == 0)
            goto INSN_1820B327F
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean28 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean29 = boolean39

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean30 = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		boolean31 = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean42

		if (boolean28 == False)
            goto INSN_1820B31CD
        endif

		System.Single single18 = netBuffer.ReadFloat()
		single11 = single18

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_1820B31CD:

		if (boolean29 == False)
            goto INSN_1820B321E
        endif
		ulong local268 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local268, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single19

		INSN_1820B321E:

		if (boolean30 == False)
            goto INSN_1820B3236
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1820B3236:

		if (boolean31 == False)
            goto INSN_1820B327F
        endif
		ulong local273 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local273, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single20

		INSN_1820B327F:

		if ( == 0)
            goto INSN_1820B32B6
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		if (boolean43 == False)
            goto INSN_1820B32B6
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean44) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_1820B32B6:

		if ( == 0)
            goto INSN_1820B32DB
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		if (boolean45 == False)
            goto INSN_1820B32DB
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_1820B32DB:

		if ( == 0)
            goto INSN_1820B32F2
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean46

		INSN_1820B32F2:

		if ( == 0)
            goto INSN_1820B3321
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		if (boolean47 == False)
            goto INSN_1820B3321
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean48) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_1820B3321:

		if ( == 0)
            goto INSN_1820B3380
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		boolean28 = boolean49

		System.Boolean boolean50 = netBuffer.ReadBoolean()
		boolean29 = boolean50

		if (boolean28 == False)
            goto INSN_1820B3360
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_1820B3360:

		if (boolean29 == False)
            goto INSN_1820B3380
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean52) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_1820B3380:

		if ( == 0)
            goto INSN_1820B33F4
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean28 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean29 = boolean54

		if (boolean28 == False)
            goto INSN_1820B33BF
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_1820B33BF:

		if (boolean29 == False)
            goto INSN_1820B33F4
        endif

		System.Single single21 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single21) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_1820B33F4:

		if ( == 0)
            goto INSN_1820B35B2
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean28 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean29 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean30 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean31 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_1820B3465
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_1820B3465:

		if (boolean29 == False)
            goto INSN_1820B34BA
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single21

		INSN_1820B34BA:

		if (boolean30 == False)
            goto INSN_1820B3508
        endif
		ulong local334 = 0

		System.Single single22 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local334, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single22

		INSN_1820B3508:

		if (boolean31 == False)
            goto INSN_1820B3533
        endif

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single23

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single24

		INSN_1820B3533:

		if ( == 0)
            goto INSN_1820B3575
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant219

		INSN_1820B3575:

		if ( == 0)
            goto INSN_1820B35A1
        endif

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single25

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single26

		INSN_1820B35A1:

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean62

		INSN_1820B35B2:

		if ( == 0)
            goto INSN_1820B3657
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean28 = boolean63

		System.Boolean boolean64 = netBuffer.ReadBoolean()
		boolean29 = boolean64

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		boolean30 = boolean65

		if (boolean28 == False)
            goto INSN_1820B3603
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean66) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_1820B3603:

		if (boolean29 == False)
            goto INSN_1820B3623
        endif

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean67) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_1820B3623:

		if (boolean30 == False)
            goto INSN_1820B3657
        endif

		System.Int32 int3216 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3216.
		this.Stealthable_StealthBushId._Identifier = int3216

		INSN_1820B3657:

		if ( == 0)
            goto INSN_1820B3807
        endif

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean28 = boolean68

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		boolean29 = boolean69

		System.Boolean boolean70 = netBuffer.ReadBoolean()
		boolean30 = boolean70

		System.Boolean boolean71 = netBuffer.ReadBoolean()
		boolean31 = boolean71

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_1820B3705
        endif
		ulong local379 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local379) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single26
		this.TargetDirection_AimDirection.z = local334

		INSN_1820B3705:

		if (boolean29 == False)
            goto INSN_1820B3725
        endif

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean74) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_1820B3725:

		if (boolean30 == False)
            goto INSN_1820B3770
        endif
		ulong local385 = 0
		ulong local386 = 0

		System.Single single27 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local386, 5000, local385) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single27

		INSN_1820B3770:

		if (boolean31 == False)
            goto INSN_1820B37C5
        endif
		ulong local390 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local390) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single27
		this.TargetDirection_Direction.z = local386

		INSN_1820B37C5:


