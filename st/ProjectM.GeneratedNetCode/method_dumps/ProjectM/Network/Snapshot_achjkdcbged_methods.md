Type: Snapshot_achjkdcbged


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_achjkdcbged
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer>& buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>& buffer_QueuedWorkstationCraftAction)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 101 = 101
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local10 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local8 += 1
		ulong local12 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local7, local12, 26) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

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
		System.Int32 24 = 24

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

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
		ulong local40 = 0

		if (item != 0)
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
		    System.Int32 38 = 38

		    [instruction error - managed method being called is null]
		    System.Int32 39 = 39

		    [instruction error - managed method being called is null]
		    System.Int32 40 = 40

		    [instruction error - managed method being called is null]
		    System.Int32 41 = 41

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
                goto INSN_182FC3425
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_182FC3425:

		    if (item == 0)
                goto INSN_182FC3471
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_182FC3471:

		    if (item == 0)
                goto INSN_182FC3486
            endif

		    netBuffer.Write()

		    INSN_182FC3486:
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local40 > abilityBar_Shared_CastTime)
                goto INSN_182FC34B0
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_182FC365E
            endif

		    INSN_182FC34B0:
		    System.Object[] local84 = new System.Object[4]

		    if (local84 == 0)
                goto INSN_182FC350A
            endif

		    if (local84 == 0)
                goto INSN_182FC6582
            endif

		    INSN_182FC350A:
		    local84[0] = local84
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local84 == 0)
                goto INSN_182FC355F
            endif

		    if (local84 == 0)
                goto INSN_182FC65A2
            endif

		    INSN_182FC355F:
		    local84[1] = local84

		    if (local88 == 0)
                goto INSN_182FC35B1
            endif

		    if (local88 == 0)
                goto INSN_182FC65C2
            endif

		    INSN_182FC35B1:
		    local84[2] = local88

		    if (local88 == 0)
                goto INSN_182FC3603
            endif

		    if (local88 == 0)
                goto INSN_182FC65E2
            endif

		    INSN_182FC3603:
		    local84[3] = local88

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local84) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_182FC365E:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182FC3672
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_182FC3676
            endif

		    INSN_182FC3672:

		    INSN_182FC3676:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_182FC3689
            endif

		    if (local40 <= 10)
                goto INSN_182FC368C
            endif

		    INSN_182FC3689:
		    ulong local96 = 0

		    INSN_182FC368C:
		    ulong local97 = 0
		    ulong local98 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local96, local98, 10, local99) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)
		    ulong local100 = 0

		    if ( == 0)
                goto INSN_182FC36E8
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_182FC36E8:

		    if ( == 0)
                goto INSN_182FC3920
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local40 > abilityBar_Shared_GlobalCooldown)
                goto INSN_182FC3707
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_182FC38B5
            endif

		    INSN_182FC3707:
		    System.Object[] local104 = new System.Object[4]

		    if (local104 == 0)
                goto INSN_182FC3761
            endif

		    if (local104 == 0)
                goto INSN_182FC6608
            endif

		    INSN_182FC3761:
		    local104[0] = local104
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local104 == 0)
                goto INSN_182FC37B6
            endif

		    if (local104 == 0)
                goto INSN_182FC6628
            endif

		    INSN_182FC37B6:
		    local104[1] = local104

		    if (local108 == 0)
                goto INSN_182FC3808
            endif

		    if (local108 == 0)
                goto INSN_182FC6648
            endif

		    INSN_182FC3808:
		    local104[2] = local108

		    if (local108 == 0)
                goto INSN_182FC385A
            endif

		    if (local108 == 0)
                goto INSN_182FC6668
            endif

		    INSN_182FC385A:
		    local104[3] = local108

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local104) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_182FC38B5:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_182FC38C9
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_182FC38CD
            endif

		    INSN_182FC38C9:

		    INSN_182FC38CD:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_182FC38E0
            endif

		    if (local40 <= 10)
                goto INSN_182FC38E3
            endif

		    INSN_182FC38E0:
		    ulong local116 = 0

		    INSN_182FC38E3:
		    ulong local117 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local116, local117, 10, local118) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182FC3920:

		    if ( == 0)
                goto INSN_182FC3935
            endif

		    netBuffer.Write()

		    INSN_182FC3935:

		    if ( == 0)
                goto INSN_182FC394A
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_182FC394A:

		    if ( == 0)
                goto INSN_182FC3B82
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local40 > abilityBar_Shared_PostCastTime)
                goto INSN_182FC3969
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_182FC3B17
            endif

		    INSN_182FC3969:
		    System.Object[] local124 = new System.Object[4]

		    if (local124 == 0)
                goto INSN_182FC39C3
            endif

		    if (local124 == 0)
                goto INSN_182FC6688
            endif

		    INSN_182FC39C3:
		    local124[0] = local124
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local124 == 0)
                goto INSN_182FC3A18
            endif

		    if (local124 == 0)
                goto INSN_182FC66AE
            endif

		    INSN_182FC3A18:
		    local124[1] = local124

		    if (local128 == 0)
                goto INSN_182FC3A6A
            endif

		    if (local128 == 0)
                goto INSN_182FC66CE
            endif

		    INSN_182FC3A6A:
		    local124[2] = local128

		    if (local128 == 0)
                goto INSN_182FC3ABC
            endif

		    if (local128 == 0)
                goto INSN_182FC66EE
            endif

		    INSN_182FC3ABC:
		    local124[3] = local128

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local124) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_182FC3B17:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_182FC3B2B
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_182FC3B2F
            endif

		    INSN_182FC3B2B:

		    INSN_182FC3B2F:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_182FC3B42
            endif

		    if (local40 <= 10)
                goto INSN_182FC3B45
            endif

		    INSN_182FC3B42:
		    ulong local136 = 0

		    INSN_182FC3B45:
		    ulong local137 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local136, local137, 10, local138) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_182FC3B82:

		    if ( == 0)
                goto INSN_182FC3BD0
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_182FC3BD0:

		    if ( == 0)
                goto INSN_182FC3BE5
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_182FC3BE5:

		    if ( == 0)
                goto INSN_182FC3BFA
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_182FC3BFA:

		    if ( == 0)
                goto INSN_182FC3C11
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_182FC3C11:

		    if ( == 0)
                goto INSN_182FC3C28
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_182FC3C28:

		    if ( == 0)
                goto INSN_182FC3C3F
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_182FC3C3F:
		endif
        

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_182FC3D57
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local8 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_182FC3D57:

		if (item == 0)
            goto INSN_182FC3ED0
        endif
		System.Int32 42 = 42

		[instruction error - managed method being called is null]
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_182FC3E0D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_182FC3E0D:

		if (length3 == 0)
            goto INSN_182FC3E59
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_182FC3E59:

		if (length3 == 0)
            goto INSN_182FC3EAB
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_182FC3EAB:

		if (length3 == 0)
            goto INSN_182FC3ED0
        endif
		ulong local182 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_182FC3ED0:
		ulong local185 = 0
		System.Int32 48 = 48

		[instruction error - managed method being called is null]
		System.Int32 49 = 49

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
            goto INSN_182FC4323
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_182FC411D
        endif
		System.Object[] local195 = new System.Object[4]

		if (local195 == 0)
            goto INSN_182FC3FC2
        endif

		if (local195 == 0)
            goto INSN_182FC6714
        endif

		INSN_182FC3FC2:
		local195[0] = local195
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_182FC4016
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_182FC6734
        endif

		INSN_182FC4016:
		local195[1] = aiMove_Shared_NextWaypoint2

		if (local198 == 0)
            goto INSN_182FC4065
        endif

		if (local198 == 0)
            goto INSN_182FC6754
        endif

		INSN_182FC4065:
		local195[2] = local198



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_achjkdcbged
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_InventoryBuffer> buffer_InventoryBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction> buffer_QueuedWorkstationCraftAction)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 26 = 26
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local8 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local6, local8, 26) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 23 = 23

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
		System.Int32 24 = 24

		[instruction error - managed method being called is null]
		System.Int32 12 = 12

		[instruction error - managed method being called is null]
		System.Int32 13 = 13

		[instruction error - managed method being called is null]
		System.Int32 14 = 14

		[instruction error - managed method being called is null]
		System.Int32 15 = 15

		[instruction error - managed method being called is null]
		System.Int32 25 = 25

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
                goto INSN_182FC1928
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182FC1928:

		    if (boolean3 == False)
                goto INSN_182FC1989
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local81 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_182FC1989:
		    ulong local82 = 0

		    if (boolean4 == False)
                goto INSN_182FC19A1
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_182FC19A1:

		    if ( == 0)
                goto INSN_182FC19EC
            endif
		    ulong local85 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local85, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_182FC19EC:

		    if ( == 0)
                goto INSN_182FC1A1D
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_182FC1A1D:

		    if ( == 0)
                goto INSN_182FC1A61
            endif
		    ulong local92 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local92, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_182FC1A61:

		    if ( == 0)
                goto INSN_182FC1A76
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_182FC1A76:

		    if ( == 0)
                goto INSN_182FC1AA6
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_182FC1AA6:

		    if ( == 0)
                goto INSN_182FC1AEA
            endif
		    ulong local99 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local99, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_182FC1AEA:

		    if ( == 0)
                goto INSN_182FC1B48
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_182FC1B48:

		    if ( == 0)
                goto INSN_182FC1B5D
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_182FC1B5D:

		    if ( == 0)
                goto INSN_182FC1B72
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_182FC1B72:

		    if ( == 0)
                goto INSN_182FC1BA3
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_182FC1BA3:

		    if ( == 0)
                goto INSN_182FC1BD4
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_182FC1BD4:

		    if ( == 0)
                goto INSN_182FC1C05
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_182FC1C05:
		endif
        

		if ( == 0)
            goto INSN_182FC1D14
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_182FC1D14
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local133 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local133) //(T elem)
		local7 += 1

		INSN_182FC1D14:

		if ( == 0)
            goto INSN_182FC1E4E
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_182FC1D6E
        endif
		ulong local145 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local145, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_182FC1D6E:

		if (boolean20 == False)
            goto INSN_182FC1DCE
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182FC1DCE:

		if (boolean21 == False)
            goto INSN_182FC1E31
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_182FC1E31:

		if (boolean22 == False)
            goto INSN_182FC1E4E
        endif
		ulong local158 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local158, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_182FC1E4E:

		if ( == 0)
            goto INSN_182FC1F06
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_182FC1ECD
        endif
		ulong local169 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local169, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local172 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local172, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_182FC1ECD:

		if (boolean24 == False)
            goto INSN_182FC1F06
        endif
		ulong local175 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local175, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local178 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local178, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_182FC1F06:

		if ( == 0)
            goto INSN_182FC1F33
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_182FC1F33
        endif
		ulong local183 = 0
		System.Int32 7 = 7

		System.Int32 int3213 = netBuffer.ReadRangedInteger(local183, 7) //(Int32 min, Int32 max)
		this.CastleWorkstation_WorkstationLevel = int3213

		INSN_182FC1F33:

		if ( == 0)
            goto INSN_182FC1F81
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		if (boolean28 == False)
            goto INSN_182FC1F81
        endif

		System.Single single8 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single8

		System.Single single9 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single9

		System.Single single10 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single10

		INSN_182FC1F81:

		if ( == 0)
            goto INSN_182FC2175
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean23 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean24 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean21 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		boolean22 = boolean32

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_182FC202D
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_182FC202D:

		if (boolean24 == False)
            goto INSN_182FC2062
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single11 = single12

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_182FC2062:

		if (boolean21 == False)
            goto INSN_182FC2097
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single11 = single13

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_182FC2097:

		if (boolean22 == False)
            goto INSN_182FC20CC
        endif

		System.Single single14 = netBuffer.ReadFloat()
		single11 = single14

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single14) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_182FC20CC:

		if ( == 0)
            goto INSN_182FC2102
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single11 = single15

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_182FC2102:

		if ( == 0)
            goto INSN_182FC2139
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single11 = single16

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_182FC2139:

		if ( == 0)
            goto INSN_182FC2153
        endif

		System.Single single17 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single17

		INSN_182FC2153:

		if ( == 0)
            goto INSN_182FC2175
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean37) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_182FC2175:

		if ( == 0)
            goto INSN_182FC2233
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()
		boolean23 = boolean38

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		this.EditableTileModel_CanRepair = boolean39

		if (boolean23 == False)
            goto INSN_182FC2200
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.EditableTileModel_CurrentEditor = networkId7

		System.Char char = System.Convert.ToChar({'128' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_182FC2200:

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsDismantling = boolean40

		System.Boolean boolean41 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsEdited = boolean41

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		this.EditableTileModel_IsRepairing = boolean42

		INSN_182FC2233:

		if ( == 0)
            goto INSN_182FC2277
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		if (boolean43 == False)
            goto INSN_182FC2277
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.FactionReference_FactionGuid._Identifier = int3214

		INSN_182FC2277:

		if ( == 0)
            goto INSN_182FC23AF
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		System.Boolean boolean46 = netBuffer.ReadBoolean()
		boolean21 = boolean46

		System.Boolean boolean47 = netBuffer.ReadBoolean()
		boolean22 = boolean47

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean48

		if (boolean44 == False)
            goto INSN_182FC22FD
        endif

		System.Single single18 = netBuffer.ReadFloat()
		single11 = single18

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_182FC22FD:

		if (boolean45 == False)
            goto INSN_182FC234E
        endif
		ulong local282 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local282, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single19

		INSN_182FC234E:

		if (boolean21 == False)
            goto INSN_182FC2366
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_182FC2366:

		if (boolean22 == False)
            goto INSN_182FC23AF
        endif
		ulong local287 = 0

		System.Single single20 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local287, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single20

		INSN_182FC23AF:

		if ( == 0)
            goto INSN_182FC23DF
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		if (boolean49 == False)
            goto INSN_182FC23DF
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_182FC23DF:

		if ( == 0)
            goto INSN_182FC2405
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		if (boolean51 == False)
            goto INSN_182FC2405
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_182FC2405:

		if ( == 0)
            goto INSN_182FC241D
        endif

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean52

		INSN_182FC241D:

		if ( == 0)
            goto INSN_182FC2545
        endif

		System.Int32 int3215 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		.Clear()
		ulong local306 = 0

		if (int3215 <= 0)
            goto INSN_182FC2545
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()

		System.Int32 int3216 = netBuffer.ReadInt32()
		ulong local315 = 0

		System.Int32 int3217 = netBuffer.ReadRangedInteger(local315, 0xFFF) //(Int32 min, Int32 max)
		ulong local318 = 0

		System.Int32 int3218 = netBuffer.ReadRangedInteger(local318, 0xFFF) //(Int32 min, Int32 max)

		System.Int32 int3219 = netBuffer.Add(local318) //(T elem)
		local306 += 1

		INSN_182FC2545:

		if ( == 0)
            goto INSN_182FC2575
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()

		if (boolean53 == False)
            goto INSN_182FC2575
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean54) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_182FC2575:

		if ( == 0)
            goto INSN_182FC25D5
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		System.Boolean boolean56 = netBuffer.ReadBoolean()

		if (boolean55 == False)
            goto INSN_182FC25B5
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean57) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_182FC25B5:

		if (boolean56 == False)
            goto INSN_182FC25D5
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean58) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_182FC25D5:

		if ( == 0)
            goto INSN_182FC264A
        endif

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean55 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean56 = boolean60

		if (boolean55 == False)
            goto INSN_182FC2615
        endif

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean61) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_182FC2615:

		if (boolean56 == False)
            goto INSN_182FC264A
        endif

		System.Single single21 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single21) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_182FC264A:

		if ( == 0)
            goto INSN_182FC280B
        endif

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		boolean55 = boolean62

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean56 = boolean63

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		if (boolean55 == False)
            goto INSN_182FC26BD
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_182FC26BD:

		if (boolean56 == False)
            goto INSN_182FC2712
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single21

		INSN_182FC2712:

		if (boolean64 == False)
            goto INSN_182FC2760
        endif
		ulong local368 = 0

		System.Single single22 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local368, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single22

		INSN_182FC2760:

		if (boolean65 == False)
            goto INSN_182FC278B
        endif

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single23

		System.Single single24 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single24

		INSN_182FC278B:

		if ( == 0)
            goto INSN_182FC27CD
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant266

		INSN_182FC27CD:

		if ( == 0)
            goto INSN_182FC27FA
        endif

		System.Single single25 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single25

		System.Single single26 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single26

		INSN_182FC27FA:

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean68

		INSN_182FC280B:

		if ( == 0)
            goto INSN_182FC28E7
        endif


