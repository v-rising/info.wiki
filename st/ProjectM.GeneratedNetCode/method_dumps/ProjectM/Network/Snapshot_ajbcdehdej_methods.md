Type: Snapshot_ajbcdehdej


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajbcdehdej
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_PerksBuffer>& buffer_PerksBuffer)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 112 = 112
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local8 += 1
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 27) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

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
		System.Int32 25 = 25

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
		System.Int32 26 = 26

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
		System.Int32 21 = 21

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]
		ulong local41 = 0

		if (item != 0)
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
		    System.Int32 38 = 38

		    [instruction error - managed method being called is null]
		    System.Int32 39 = 39

		    [instruction error - managed method being called is null]
		    System.Int32 40 = 40

		    [instruction error - managed method being called is null]
		    System.Int32 41 = 41

		    [instruction error - managed method being called is null]
		    System.Int32 42 = 42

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
                goto INSN_18350B0CD
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_18350B0CD:

		    if (item == 0)
                goto INSN_18350B119
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_18350B119:

		    if (item == 0)
                goto INSN_18350B12E
            endif

		    netBuffer.Write()

		    INSN_18350B12E:
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local41 > abilityBar_Shared_CastTime)
                goto INSN_18350B158
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_18350B306
            endif

		    INSN_18350B158:
		    System.Object[] local85 = new System.Object[4]

		    if (local85 == 0)
                goto INSN_18350B1B2
            endif

		    if (local85 == 0)
                goto INSN_18350EC1F
            endif

		    INSN_18350B1B2:
		    local85[0] = local85
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local85 == 0)
                goto INSN_18350B207
            endif

		    if (local85 == 0)
                goto INSN_18350EC3F
            endif

		    INSN_18350B207:
		    local85[1] = local85

		    if (local89 == 0)
                goto INSN_18350B259
            endif

		    if (local89 == 0)
                goto INSN_18350EC5F
            endif

		    INSN_18350B259:
		    local85[2] = local89

		    if (local89 == 0)
                goto INSN_18350B2AB
            endif

		    if (local89 == 0)
                goto INSN_18350EC7F
            endif

		    INSN_18350B2AB:
		    local85[3] = local89

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local85) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_18350B306:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18350B31A
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_18350B31E
            endif

		    INSN_18350B31A:

		    INSN_18350B31E:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_18350B331
            endif

		    if (local41 <= 10)
                goto INSN_18350B334
            endif

		    INSN_18350B331:
		    ulong local97 = 0

		    INSN_18350B334:
		    ulong local98 = 0
		    ulong local99 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local97, local99, 10, local100) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    ulong local101 = 0

		    if ( == 0)
                goto INSN_18350B390
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_18350B390:

		    if ( == 0)
                goto INSN_18350B5C8
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local41 > abilityBar_Shared_GlobalCooldown)
                goto INSN_18350B3AF
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_18350B55D
            endif

		    INSN_18350B3AF:
		    System.Object[] local105 = new System.Object[4]

		    if (local105 == 0)
                goto INSN_18350B409
            endif

		    if (local105 == 0)
                goto INSN_18350ECA5
            endif

		    INSN_18350B409:
		    local105[0] = local105
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local105 == 0)
                goto INSN_18350B45E
            endif

		    if (local105 == 0)
                goto INSN_18350ECC5
            endif

		    INSN_18350B45E:
		    local105[1] = local105

		    if (local109 == 0)
                goto INSN_18350B4B0
            endif

		    if (local109 == 0)
                goto INSN_18350ECE5
            endif

		    INSN_18350B4B0:
		    local105[2] = local109

		    if (local109 == 0)
                goto INSN_18350B502
            endif

		    if (local109 == 0)
                goto INSN_18350ED05
            endif

		    INSN_18350B502:
		    local105[3] = local109

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local105) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_18350B55D:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18350B571
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_18350B575
            endif

		    INSN_18350B571:

		    INSN_18350B575:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_18350B588
            endif

		    if (local41 <= 10)
                goto INSN_18350B58B
            endif

		    INSN_18350B588:
		    ulong local117 = 0

		    INSN_18350B58B:
		    ulong local118 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local117, local118, 10, local119) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18350B5C8:

		    if ( == 0)
                goto INSN_18350B5DD
            endif

		    netBuffer.Write()

		    INSN_18350B5DD:

		    if ( == 0)
                goto INSN_18350B5F2
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_18350B5F2:

		    if ( == 0)
                goto INSN_18350B82A
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local41 > abilityBar_Shared_PostCastTime)
                goto INSN_18350B611
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_18350B7BF
            endif

		    INSN_18350B611:
		    System.Object[] local125 = new System.Object[4]

		    if (local125 == 0)
                goto INSN_18350B66B
            endif

		    if (local125 == 0)
                goto INSN_18350ED25
            endif

		    INSN_18350B66B:
		    local125[0] = local125
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local125 == 0)
                goto INSN_18350B6C0
            endif

		    if (local125 == 0)
                goto INSN_18350ED4B
            endif

		    INSN_18350B6C0:
		    local125[1] = local125

		    if (local129 == 0)
                goto INSN_18350B712
            endif

		    if (local129 == 0)
                goto INSN_18350ED6B
            endif

		    INSN_18350B712:
		    local125[2] = local129

		    if (local129 == 0)
                goto INSN_18350B764
            endif

		    if (local129 == 0)
                goto INSN_18350ED8B
            endif

		    INSN_18350B764:
		    local125[3] = local129

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local125) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_18350B7BF:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18350B7D3
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_18350B7D7
            endif

		    INSN_18350B7D3:

		    INSN_18350B7D7:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18350B7EA
            endif

		    if (local41 <= 10)
                goto INSN_18350B7ED
            endif

		    INSN_18350B7EA:
		    ulong local137 = 0

		    INSN_18350B7ED:
		    ulong local138 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local137, local138, 10, local139) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_18350B82A:

		    if ( == 0)
                goto INSN_18350B878
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_18350B878:

		    if ( == 0)
                goto INSN_18350B88D
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_18350B88D:

		    if ( == 0)
                goto INSN_18350B8A2
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_18350B8A2:

		    if ( == 0)
                goto INSN_18350B8B9
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_18350B8B9:

		    if ( == 0)
                goto INSN_18350B8D0
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_18350B8D0:

		    if ( == 0)
                goto INSN_18350B8E7
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_18350B8E7:
		endif
        

		if ( == 0)
            goto INSN_18350B9F7
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_18350B9F7
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local8 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_18350B9F7:

		if (item == 0)
            goto INSN_18350BB70
        endif
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		System.Int32 46 = 46

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_18350BAAD
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_18350BAAD:

		if (length3 == 0)
            goto INSN_18350BAF9
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_18350BAF9:

		if (length3 == 0)
            goto INSN_18350BB4B
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_18350BB4B:

		if (length3 == 0)
            goto INSN_18350BB70
        endif
		ulong local183 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_18350BB70:

		if ( == 0)
            goto INSN_18350C39B
        endif
		System.Int32 49 = 49

		[instruction error - managed method being called is null]
		System.Int32 50 = 50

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
            goto INSN_18350BFC4
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_18350BDBE
        endif
		System.Object[] local196 = new System.Object[4]

		if (local196 == 0)
            goto INSN_18350BC63
        endif

		if (local196 == 0)
            goto INSN_18350EDB1
        endif

		INSN_18350BC63:
		local196[0] = local196
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_18350BCB7
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_18350EDD1
        endif

		INSN_18350BCB7:
		local196[1] = aiMove_Shared_NextWaypoint2



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ajbcdehdej
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_PerksBuffer> buffer_PerksBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 27 = 27
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 24 = 24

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
		System.Int32 25 = 25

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
		System.Int32 26 = 26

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
		System.Int32 21 = 21

		[instruction error - managed method being called is null]
		System.Int32 22 = 22

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

		[instruction error - managed method being called is null]

		if (local6 != 0)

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
                goto INSN_183509216
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId
		    System.Int64 local76 = 339

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183509216:

		    if (boolean3 == False)
                goto INSN_183509277
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2
		    System.Int64 local82 = 340

		    [instruction error - managed method being called is null]
		    ulong local85 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_183509277:
		    ulong local86 = 0

		    if (boolean4 == False)
                goto INSN_18350928F
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_18350928F:

		    if ( == 0)
                goto INSN_1835092DA
            endif
		    System.Int64 local89 = 2
		    ulong local90 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local90, 10, local89) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_1835092DA:

		    if ( == 0)
                goto INSN_18350930A
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_18350930A:

		    if ( == 0)
                goto INSN_18350934D
            endif
		    System.Int64 local97 = 2
		    ulong local98 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local98, 10, local97) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_18350934D:

		    if ( == 0)
                goto INSN_183509361
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_183509361:

		    if ( == 0)
                goto INSN_183509390
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_183509390:

		    if ( == 0)
                goto INSN_1835093D3
            endif
		    System.Int64 local105 = 2
		    ulong local106 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local106, 10, local105) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_1835093D3:

		    if ( == 0)
                goto INSN_183509430
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3
		    System.Int64 local110 = 341

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_183509430:

		    if ( == 0)
                goto INSN_183509444
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_183509444:

		    if ( == 0)
                goto INSN_183509458
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_183509458:

		    if ( == 0)
                goto INSN_183509488
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_183509488:

		    if ( == 0)
                goto INSN_1835094B8
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_1835094B8:

		    if ( == 0)
                goto INSN_1835094E9
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_1835094E9:
		endif
        

		if ( == 0)
            goto INSN_1835095F4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()
		System.Int64 local135 = 342

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_1835095F4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local140 = 342

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local143 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local143) //(T elem)
		local7 += 1

		INSN_1835095F4:

		if ( == 0)
            goto INSN_18350972E
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_18350964E
        endif
		ulong local155 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local155, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_18350964E:

		if (boolean20 == False)
            goto INSN_1835096AE
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5
		System.Int64 local159 = 343

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835096AE:

		if (boolean21 == False)
            goto INSN_183509711
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6
		System.Int64 local165 = 344

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_183509711:

		if (boolean22 == False)
            goto INSN_18350972E
        endif
		ulong local170 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local170, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_18350972E:

		if ( == 0)
            goto INSN_1835097E6
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_1835097AD
        endif
		ulong local181 = 0
		System.Int64 local182 = 0x3200

		System.Int32 int329 = netBuffer.ReadRangedInteger(local181, local182) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local185 = 0
		System.Int64 local186 = 0x3200

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local185, local186) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_1835097AD:

		if (boolean24 == False)
            goto INSN_1835097E6
        endif
		ulong local189 = 0
		System.Int64 local190 = 0x3200

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local189, local190) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local193 = 0
		System.Int64 local194 = 0x3200

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local193, local194) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_1835097E6:

		if ( == 0)
            goto INSN_1835099DA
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
            goto INSN_183509892
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_183509892:

		if (boolean24 == False)
            goto INSN_1835098C7
        endif

		System.Single single9 = netBuffer.ReadFloat()
		single8 = single9

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_1835098C7:

		if (boolean21 == False)
            goto INSN_1835098FC
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single8 = single10

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_1835098FC:

		if (boolean22 == False)
            goto INSN_183509931
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single8 = single11

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_183509931:

		if ( == 0)
            goto INSN_183509967
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single8 = single12

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_183509967:

		if ( == 0)
            goto INSN_18350999E
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single8 = single13

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_18350999E:

		if ( == 0)
            goto INSN_1835099B8
        endif

		System.Single single14 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single14

		INSN_1835099B8:

		if ( == 0)
            goto INSN_1835099DA
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean35) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_1835099DA:

		if ( == 0)
            goto INSN_183509A1E
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		if (boolean36 == False)
            goto INSN_183509A1E
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_183509A1E:

		if ( == 0)
            goto INSN_183509B56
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
            goto INSN_183509AA4
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single8 = single15

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_183509AA4:

		if (boolean24 == False)
            goto INSN_183509AF5
        endif
		System.Int64 local268 = 2
		ulong local270 = 0

		System.Single single16 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local270, 100000, local268) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single16

		INSN_183509AF5:

		if (boolean21 == False)
            goto INSN_183509B0D
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_183509B0D:

		if (boolean22 == False)
            goto INSN_183509B56
        endif
		System.Int64 local274 = 2
		ulong local276 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local276, 100000, local274) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single17

		INSN_183509B56:

		if ( == 0)
            goto INSN_183509B85
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()

		if (boolean42 == False)
            goto INSN_183509B85
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean43) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_183509B85:

		if ( == 0)
            goto INSN_183509BAA
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		if (boolean44 == False)
            goto INSN_183509BAA
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_183509BAA:

		if ( == 0)
            goto INSN_183509BC1
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean45

		INSN_183509BC1:

		if ( == 0)
            goto INSN_183509CF5
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()
		System.Int64 local293 = 345

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local296 = 0

		if (int3214 <= 0)
            goto INSN_183509CF5
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		System.Int64 local300 = 345

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3215 = netBuffer.ReadInt32()
		ulong local306 = 0
		System.Int64 local307 = 0xFFF

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local306, local307) //(Int32 min, Int32 max)
		ulong local310 = 0
		System.Int64 local311 = 0xFFF

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local310, local311) //(Int32 min, Int32 max)

		System.Int32 int3218 = netBuffer.Add(local310) //(T elem)
		local296 += 1

		INSN_183509CF5:

		if ( == 0)
            goto INSN_183509D25
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		if (boolean46 == False)
            goto INSN_183509D25
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean47) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_183509D25:

		if ( == 0)
            goto INSN_183509D85
        endif

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_183509D65
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_183509D65:

		if (boolean49 == False)
            goto INSN_183509D85
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean51) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_183509D85:

		if ( == 0)
            goto INSN_183509DFA
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean48 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean49 = boolean53

		if (boolean48 == False)
            goto INSN_183509DC5
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_183509DC5:

		if (boolean49 == False)
            goto INSN_183509DFA
        endif

		System.Single single18 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_183509DFA:

		if ( == 0)
            goto INSN_183509FBB
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean48 = boolean55

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean49 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		if (boolean48 == False)
            goto INSN_183509E6D
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_183509E6D:

		if (boolean49 == False)
            goto INSN_183509EC2
        endif
		System.Int64 local360 = 1
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local360) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single18

		INSN_183509EC2:

		if (boolean57 == False)
            goto INSN_183509F10
        endif
		System.Int64 local362 = 3
		ulong local363 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local363, 15, local362) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single19

		INSN_183509F10:

		if (boolean58 == False)
            goto INSN_183509F3B
        endif

		System.Single single20 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single20

		System.Single single21 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single21

		INSN_183509F3B:

		if ( == 0)
            goto INSN_183509F7D
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant202

		INSN_183509F7D:

		if ( == 0)
            goto INSN_183509FAA
        endif

		System.Single single22 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single22

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single23

		INSN_183509FAA:

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean61

		INSN_183509FBB:

		if ( == 0)
            goto INSN_183509FE1
        endif

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		if (boolean62 == False)
            goto INSN_183509FE1
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.NPCServantColorIndex_EyeColorIndex = byte2

		INSN_183509FE1:

		if ( == 0)
            goto INSN_18350A031
        endif

		System.Int32 int3219 = netBuffer.ReadInt32()

		boolean49.Clear()

		if (int3219 <= 0)
            goto INSN_18350A031
        endif

		System.Int32 int3220 = netBuffer.ReadInt32()

		System.Int32 int3221 = boolean49.Add(int3220) //(T elem)

		if (int3219 != 0)
            goto INSN_18350A010
        endif

		INSN_18350A031:

		if ( == 0)
            goto INSN_18350A0A4
        endif

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		if (boolean63 == False)
            goto INSN_18350A0A4
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.ServantConnectedCoffin_CoffinEntity = networkId8
		System.Int64 local391 = 346

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_18350A0A4:

		if ( == 0)
            goto INSN_18350A43B
        endif

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		System.Boolean boolean65 = netBuffer.ReadBoolean()
		boolean58 = boolean65

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		System.Boolean boolean68 = netBuffer.ReadBoolean()

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		System.Boolean boolean71 = netBuffer.ReadBoolean()


