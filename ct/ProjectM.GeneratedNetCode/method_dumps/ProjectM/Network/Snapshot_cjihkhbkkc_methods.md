Type: Snapshot_cjihkhbkkc


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjihkhbkkc
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 58 = 58
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 10) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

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
		ulong local22 = 0

		if (item != 0)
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
                goto INSN_184F257F7
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184F257F7:

		    if (item == 0)
                goto INSN_184F25843
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184F25843:

		    if (item == 0)
                goto INSN_184F25858
            endif

		    netBuffer.Write()

		    INSN_184F25858:

		    if ( == 0)
                goto INSN_184F25A97
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local22 > abilityBar_Shared_CastTime)
                goto INSN_184F2587F
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_184F25A27
            endif

		    INSN_184F2587F:
		    System.Object[] local66 = new System.Object[4]

		    if (local66 == 0)
                goto INSN_184F258D3
            endif

		    if (local66 == 0)
                goto INSN_184F2726D
            endif

		    INSN_184F258D3:
		    local66[0] = local66
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local66 == 0)
                goto INSN_184F25928
            endif

		    if (local66 == 0)
                goto INSN_184F2728D
            endif

		    INSN_184F25928:
		    local66[1] = local66

		    if (local70 == 0)
                goto INSN_184F2597A
            endif

		    if (local70 == 0)
                goto INSN_184F272AD
            endif

		    INSN_184F2597A:
		    local66[2] = local70

		    if (local70 == 0)
                goto INSN_184F259CC
            endif

		    if (local70 == 0)
                goto INSN_184F272CD
            endif

		    INSN_184F259CC:
		    local66[3] = local70

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local66) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_184F25A27:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F25A3B
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_184F25A3F
            endif

		    INSN_184F25A3B:

		    INSN_184F25A3F:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184F25A52
            endif

		    if (local22 <= 10)
                goto INSN_184F25A55
            endif

		    INSN_184F25A52:
		    ulong local78 = 0

		    INSN_184F25A55:
		    ulong local79 = 0
		    ulong local80 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local78, local80, 10, local81) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F25A97:
		    ulong local82 = 0

		    if ( == 0)
                goto INSN_184F25AB1
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_184F25AB1:

		    if ( == 0)
                goto INSN_184F25CE3
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local22 > abilityBar_Shared_GlobalCooldown)
                goto INSN_184F25AD0
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_184F25C78
            endif

		    INSN_184F25AD0:
		    System.Object[] local86 = new System.Object[4]

		    if (local86 == 0)
                goto INSN_184F25B24
            endif

		    if (local86 == 0)
                goto INSN_184F272F3
            endif

		    INSN_184F25B24:
		    local86[0] = local86
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local86 == 0)
                goto INSN_184F25B79
            endif

		    if (local86 == 0)
                goto INSN_184F27313
            endif

		    INSN_184F25B79:
		    local86[1] = local86

		    if (local90 == 0)
                goto INSN_184F25BCB
            endif

		    if (local90 == 0)
                goto INSN_184F27333
            endif

		    INSN_184F25BCB:
		    local86[2] = local90

		    if (local90 == 0)
                goto INSN_184F25C1D
            endif

		    if (local90 == 0)
                goto INSN_184F27353
            endif

		    INSN_184F25C1D:
		    local86[3] = local90

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local86) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_184F25C78:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184F25C8C
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_184F25C90
            endif

		    INSN_184F25C8C:

		    INSN_184F25C90:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184F25CA3
            endif

		    if (local22 <= 10)
                goto INSN_184F25CA6
            endif

		    INSN_184F25CA3:
		    ulong local98 = 0

		    INSN_184F25CA6:
		    ulong local99 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local98, local99, 10, local100) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F25CE3:

		    if ( == 0)
                goto INSN_184F25CF8
            endif

		    netBuffer.Write()

		    INSN_184F25CF8:

		    if ( == 0)
                goto INSN_184F25D0D
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_184F25D0D:

		    if ( == 0)
                goto INSN_184F25F3F
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local22 > abilityBar_Shared_PostCastTime)
                goto INSN_184F25D2C
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_184F25ED4
            endif

		    INSN_184F25D2C:
		    System.Object[] local106 = new System.Object[4]

		    if (local106 == 0)
                goto INSN_184F25D80
            endif

		    if (local106 == 0)
                goto INSN_184F27373
            endif

		    INSN_184F25D80:
		    local106[0] = local106
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local106 == 0)
                goto INSN_184F25DD5
            endif

		    if (local106 == 0)
                goto INSN_184F27399
            endif

		    INSN_184F25DD5:
		    local106[1] = local106

		    if (local110 == 0)
                goto INSN_184F25E27
            endif

		    if (local110 == 0)
                goto INSN_184F273B9
            endif

		    INSN_184F25E27:
		    local106[2] = local110

		    if (local110 == 0)
                goto INSN_184F25E79
            endif

		    if (local110 == 0)
                goto INSN_184F273D9
            endif

		    INSN_184F25E79:
		    local106[3] = local110

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local106) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_184F25ED4:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184F25EE8
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_184F25EEC
            endif

		    INSN_184F25EE8:

		    INSN_184F25EEC:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184F25EFF
            endif

		    if (local22 <= 10)
                goto INSN_184F25F02
            endif

		    INSN_184F25EFF:
		    ulong local118 = 0

		    INSN_184F25F02:
		    ulong local119 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local118, local119, 10, local120) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184F25F3F:

		    if ( == 0)
                goto INSN_184F25F8C
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184F25F8C:

		    if ( == 0)
                goto INSN_184F25FA0
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_184F25FA0:

		    if ( == 0)
                goto INSN_184F25FB4
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_184F25FB4:

		    if ( == 0)
                goto INSN_184F25FCA
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_184F25FCA:

		    if ( == 0)
                goto INSN_184F25FE1
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_184F25FE1:

		    if ( == 0)
                goto INSN_184F25FF8
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_184F25FF8:
		endif
        

		if ( == 0)
            goto INSN_184F26107
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184F26107
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_184F26107:

		if (item == 0)
            goto INSN_184F262F2
        endif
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

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_184F26244
        endif
		System.Single _Value6 = this.DynamicCollision_AgainstPlayers_HardnessThreshold._Value

		netBuffer.Write(_Value6) //(Single source)

		INSN_184F26244:

		if (length3 == 0)
            goto INSN_184F2625C
        endif
		System.Single _Value7 = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		netBuffer.Write(_Value7) //(Single source)

		INSN_184F2625C:

		if (length3 == 0)
            goto INSN_184F26274
        endif
		System.Single _Value8 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		netBuffer.Write(_Value8) //(Single source)

		INSN_184F26274:

		if (length3 == 0)
            goto INSN_184F2628C
        endif
		System.Single _Value9 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		netBuffer.Write(_Value9) //(Single source)

		INSN_184F2628C:

		if ( == 0)
            goto INSN_184F262A5
        endif
		System.Single _Value10 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		netBuffer.Write(_Value10) //(Single source)

		INSN_184F262A5:

		if ( == 0)
            goto INSN_184F262BF
        endif
		System.Single _Value11 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		netBuffer.Write(_Value11) //(Single source)

		INSN_184F262BF:

		if ( == 0)
            goto INSN_184F262D9
        endif
		System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)

		INSN_184F262D9:

		if ( == 0)
            goto INSN_184F262F2
        endif
		System.Boolean _Value12 = this.DynamicCollision_IsActive._Value

		netBuffer.Write(_Value12) //(Boolean value)

		INSN_184F262F2:

		if ( == 0)
            goto INSN_184F2684E
        endif
		System.Int32 35 = 35

		[instruction error - managed method being called is null]
		System.Int32 36 = 36

		[instruction error - managed method being called is null]
		System.Int32 37 = 37

		[instruction error - managed method being called is null]
		System.Int32 38 = 38

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (length3 == 0)
            goto INSN_184F263B3
        endif
		System.Single _Value13 = this.Health_MaxHealth._Value

		netBuffer.Write(_Value13) //(Single source)

		INSN_184F263B3:

		if (length3 == 0)
            goto INSN_184F265F9
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local22 > health_MaxRecoveryHealth)
            goto INSN_184F263DC
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184F2658A
        endif

		INSN_184F263DC:
		System.Object[] local188 = new System.Object[4]

		if (local188 == 0)
            goto INSN_184F26430
        endif

		if (local188 == 0)
            goto INSN_184F273F9
        endif

		INSN_184F26430:
		local188[0] = local188
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local188 == 0)
            goto INSN_184F26488
        endif

		if (local188 == 0)
            goto INSN_184F2741F
        endif

		INSN_184F26488:
		local188[1] = local188

		if (local192 == 0)
            goto INSN_184F264DA
        endif

		if (local192 == 0)
            goto INSN_184F2743F
        endif

		INSN_184F264DA:
		local188[2] = local192

		if (local192 == 0)
            goto INSN_184F2652C
        endif

		if (local192 == 0)
            goto INSN_184F2745F
        endif

		INSN_184F2652C:
		local188[3] = local192

		System.String string4 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local188) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184F2658A:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184F2659E
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184F265A2
        endif

		INSN_184F2659E:

		INSN_184F265A2:

		[instruction error - managed method being called is null]

		if (string4 != 0)
            goto INSN_184F265B5
        endif

		if (local22 <= 100000)
            goto INSN_184F265B8
        endif

		INSN_184F265B5:

		INSN_184F265B8:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local22, local22, 100000, local201) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184F265F9:

		if (length3 == 0)
            goto INSN_184F26611
        endif

		netBuffer.Write(local22) //(Double source)

		INSN_184F26611:

		if (length3 == 0)
            goto INSN_184F2684E
        endif
		System.Single health_Value = this.Health_Value

		if (local22 > health_Value)
            goto INSN_184F26631
        endif

		if (health_Value <= 100000)
            goto INSN_184F267DF
        endif

		INSN_184F26631:
		System.Object[] local204 = new System.Object[4]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cjihkhbkkc
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 10 = 10
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 9 = 9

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
                goto INSN_184F246B8
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F246B8:

		    if (boolean3 == False)
                goto INSN_184F24719
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local63 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F24719:
		    ulong local64 = 0

		    if (boolean4 == False)
                goto INSN_184F24731
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184F24731:

		    if ( == 0)
                goto INSN_184F2477C
            endif
		    ulong local67 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local67, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_184F2477C:

		    if ( == 0)
                goto INSN_184F247AC
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_184F247AC:

		    if ( == 0)
                goto INSN_184F247EF
            endif
		    ulong local74 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local74, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_184F247EF:

		    if ( == 0)
                goto INSN_184F24803
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_184F24803:

		    if ( == 0)
                goto INSN_184F24832
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_184F24832:

		    if ( == 0)
                goto INSN_184F24875
            endif
		    ulong local81 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local81, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_184F24875:

		    if ( == 0)
                goto INSN_184F248D2
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184F248D2:

		    if ( == 0)
                goto INSN_184F248E6
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_184F248E6:

		    if ( == 0)
                goto INSN_184F248FA
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_184F248FA:

		    if ( == 0)
                goto INSN_184F2492A
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_184F2492A:

		    if ( == 0)
                goto INSN_184F2495A
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_184F2495A:

		    if ( == 0)
                goto INSN_184F2498A
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_184F2498A:
		endif
        

		if ( == 0)
            goto INSN_184F24A94
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_184F24A94
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local115 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local115) //(T elem)
		local5 += 1

		INSN_184F24A94:

		if ( == 0)
            goto INSN_184F24C7E
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()

		System.Boolean boolean26 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184F24B39
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_184F24B39:

		if (boolean20 == False)
            goto INSN_184F24B6E
        endif

		System.Single single9 = netBuffer.ReadFloat()
		single8 = single9

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_184F24B6E:

		if (boolean21 == False)
            goto INSN_184F24BA3
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single8 = single10

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_184F24BA3:

		if (boolean22 == False)
            goto INSN_184F24BD8
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single8 = single11

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_184F24BD8:

		if ( == 0)
            goto INSN_184F24C0E
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single8 = single12

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_184F24C0E:

		if ( == 0)
            goto INSN_184F24C44
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single8 = single13

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_184F24C44:

		if ( == 0)
            goto INSN_184F24C5D
        endif

		System.Single single14 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single14

		INSN_184F24C5D:

		if ( == 0)
            goto INSN_184F24C7E
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean27) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_184F24C7E:

		if ( == 0)
            goto INSN_184F24DB5
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean19 = boolean28

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean20 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean21 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean22 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean32

		if (boolean19 == False)
            goto INSN_184F24D03
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single8 = single15

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_184F24D03:

		if (boolean20 == False)
            goto INSN_184F24D54
        endif
		ulong local186 = 0

		System.Single single16 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local186, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single16

		INSN_184F24D54:

		if (boolean21 == False)
            goto INSN_184F24D6C
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184F24D6C:

		if (boolean22 == False)
            goto INSN_184F24DB5
        endif
		ulong local191 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local191, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single17

		INSN_184F24DB5:

		if ( == 0)
            goto INSN_184F24DEC
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		if (boolean33 == False)
            goto INSN_184F24DEC
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean34) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_184F24DEC:

		if ( == 0)
            goto INSN_184F24E4B
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()
		boolean19 = boolean35

		System.Boolean boolean36 = netBuffer.ReadBoolean()
		boolean20 = boolean36

		if (boolean19 == False)
            goto INSN_184F24E2B
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean37) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool4

		INSN_184F24E2B:

		if (boolean20 == False)
            goto INSN_184F24E4B
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean38) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool5

		INSN_184F24E4B:

		if ( == 0)
            goto INSN_184F24EBF
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean19 = boolean39

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean20 = boolean40

		if (boolean19 == False)
            goto INSN_184F24E8A
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean41) //(Boolean value)
		this.Movement_CanMove = modifiableBool6

		INSN_184F24E8A:

		if (boolean20 == False)
            goto INSN_184F24EBF
        endif

		System.Single single18 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_184F24EBF:

		if ( == 0)
            goto INSN_184F2507D
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()
		boolean19 = boolean42

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean20 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		boolean21 = boolean44

		System.Boolean boolean45 = netBuffer.ReadBoolean()
		boolean22 = boolean45

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		System.Boolean boolean47 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184F24F30
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_184F24F30:

		if (boolean20 == False)
            goto INSN_184F24F85
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single18

		INSN_184F24F85:

		if (boolean21 == False)
            goto INSN_184F24FD3
        endif
		ulong local240 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local240, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single19

		INSN_184F24FD3:

		if (boolean22 == False)
            goto INSN_184F24FFE
        endif

		System.Single single20 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single20

		System.Single single21 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single21

		INSN_184F24FFE:

		if ( == 0)
            goto INSN_184F25040
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant155

		INSN_184F25040:

		if ( == 0)
            goto INSN_184F2506C
        endif

		System.Single single22 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single22

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single23

		INSN_184F2506C:

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean48

		INSN_184F2507D:

		if ( == 0)
            goto INSN_184F2522D
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		boolean19 = boolean49

		System.Boolean boolean50 = netBuffer.ReadBoolean()
		boolean20 = boolean50

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean21 = boolean51

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean22 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()

		System.Boolean boolean54 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184F2512B
        endif
		ulong local268 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local268) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single23
		this.TargetDirection_AimDirection.z = local240

		INSN_184F2512B:

		if (boolean20 == False)
            goto INSN_184F2514B
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean55) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool7

		INSN_184F2514B:

		if (boolean21 == False)
            goto INSN_184F25196
        endif
		ulong local274 = 0
		ulong local275 = 0

		System.Single single24 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local275, 5000, local274) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single24

		INSN_184F25196:

		if (boolean22 == False)
            goto INSN_184F251EB
        endif
		ulong local279 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local279) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single24
		this.TargetDirection_Direction.z = local275

		INSN_184F251EB:

		if ( == 0)
            goto INSN_184F2520C
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean56) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool8

		INSN_184F2520C:

		if ( == 0)
            goto INSN_184F2522D
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean57) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool9

		INSN_184F2522D:

		if ( == 0)
            goto INSN_184F252AF
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		if (boolean58 == False)
            goto INSN_184F252AF
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId5

		System.Char char = System.Convert.ToChar({'533' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_184F252AF:
		return


