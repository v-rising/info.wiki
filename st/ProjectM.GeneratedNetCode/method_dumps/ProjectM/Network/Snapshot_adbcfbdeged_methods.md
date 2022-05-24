Type: Snapshot_adbcfbdeged


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbcfbdeged
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 78 = 78
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local6 += 1
		ulong local10 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local5, local10, 19) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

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
		ulong local31 = 0

		if (item != 0)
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
                goto INSN_1835DC07F
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1835DC07F:

		    if (item == 0)
                goto INSN_1835DC0CB
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1835DC0CB:

		    if (item == 0)
                goto INSN_1835DC0E0
            endif

		    netBuffer.Write()

		    INSN_1835DC0E0:

		    if ( == 0)
                goto INSN_1835DC31F
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local31 > abilityBar_Shared_CastTime)
                goto INSN_1835DC107
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_1835DC2AF
            endif

		    INSN_1835DC107:
		    System.Object[] local75 = new System.Object[4]

		    if (local75 == 0)
                goto INSN_1835DC15B
            endif

		    if (local75 == 0)
                goto INSN_1835DE934
            endif

		    INSN_1835DC15B:
		    local75[0] = local75
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local75 == 0)
                goto INSN_1835DC1B0
            endif

		    if (local75 == 0)
                goto INSN_1835DE954
            endif

		    INSN_1835DC1B0:
		    local75[1] = local75

		    if (local79 == 0)
                goto INSN_1835DC202
            endif

		    if (local79 == 0)
                goto INSN_1835DE974
            endif

		    INSN_1835DC202:
		    local75[2] = local79

		    if (local79 == 0)
                goto INSN_1835DC254
            endif

		    if (local79 == 0)
                goto INSN_1835DE994
            endif

		    INSN_1835DC254:
		    local75[3] = local79

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local75) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_1835DC2AF:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1835DC2C3
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_1835DC2C7
            endif

		    INSN_1835DC2C3:

		    INSN_1835DC2C7:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1835DC2DA
            endif

		    if (local31 <= 10)
                goto INSN_1835DC2DD
            endif

		    INSN_1835DC2DA:
		    ulong local87 = 0

		    INSN_1835DC2DD:
		    ulong local88 = 0
		    ulong local89 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local87, local89, 10, local90) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835DC31F:
		    ulong local91 = 0

		    if ( == 0)
                goto INSN_1835DC339
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1835DC339:

		    if ( == 0)
                goto INSN_1835DC56B
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local31 > abilityBar_Shared_GlobalCooldown)
                goto INSN_1835DC358
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_1835DC500
            endif

		    INSN_1835DC358:
		    System.Object[] local95 = new System.Object[4]

		    if (local95 == 0)
                goto INSN_1835DC3AC
            endif

		    if (local95 == 0)
                goto INSN_1835DE9BA
            endif

		    INSN_1835DC3AC:
		    local95[0] = local95
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local95 == 0)
                goto INSN_1835DC401
            endif

		    if (local95 == 0)
                goto INSN_1835DE9DA
            endif

		    INSN_1835DC401:
		    local95[1] = local95

		    if (local99 == 0)
                goto INSN_1835DC453
            endif

		    if (local99 == 0)
                goto INSN_1835DE9FA
            endif

		    INSN_1835DC453:
		    local95[2] = local99

		    if (local99 == 0)
                goto INSN_1835DC4A5
            endif

		    if (local99 == 0)
                goto INSN_1835DEA1A
            endif

		    INSN_1835DC4A5:
		    local95[3] = local99

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local95) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_1835DC500:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1835DC514
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_1835DC518
            endif

		    INSN_1835DC514:

		    INSN_1835DC518:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1835DC52B
            endif

		    if (local31 <= 10)
                goto INSN_1835DC52E
            endif

		    INSN_1835DC52B:
		    ulong local107 = 0

		    INSN_1835DC52E:
		    ulong local108 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local107, local108, 10, local109) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835DC56B:

		    if ( == 0)
                goto INSN_1835DC580
            endif

		    netBuffer.Write()

		    INSN_1835DC580:

		    if ( == 0)
                goto INSN_1835DC595
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_1835DC595:

		    if ( == 0)
                goto INSN_1835DC7C7
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local31 > abilityBar_Shared_PostCastTime)
                goto INSN_1835DC5B4
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_1835DC75C
            endif

		    INSN_1835DC5B4:
		    System.Object[] local115 = new System.Object[4]

		    if (local115 == 0)
                goto INSN_1835DC608
            endif

		    if (local115 == 0)
                goto INSN_1835DEA3A
            endif

		    INSN_1835DC608:
		    local115[0] = local115
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local115 == 0)
                goto INSN_1835DC65D
            endif

		    if (local115 == 0)
                goto INSN_1835DEA60
            endif

		    INSN_1835DC65D:
		    local115[1] = local115

		    if (local119 == 0)
                goto INSN_1835DC6AF
            endif

		    if (local119 == 0)
                goto INSN_1835DEA80
            endif

		    INSN_1835DC6AF:
		    local115[2] = local119

		    if (local119 == 0)
                goto INSN_1835DC701
            endif

		    if (local119 == 0)
                goto INSN_1835DEAA0
            endif

		    INSN_1835DC701:
		    local115[3] = local119

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local115) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_1835DC75C:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1835DC770
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_1835DC774
            endif

		    INSN_1835DC770:

		    INSN_1835DC774:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1835DC787
            endif

		    if (local31 <= 10)
                goto INSN_1835DC78A
            endif

		    INSN_1835DC787:
		    ulong local127 = 0

		    INSN_1835DC78A:
		    ulong local128 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local127, local128, 10, local129) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1835DC7C7:

		    if ( == 0)
                goto INSN_1835DC815
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1835DC815:

		    if ( == 0)
                goto INSN_1835DC82A
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_1835DC82A:

		    if ( == 0)
                goto INSN_1835DC83F
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_1835DC83F:

		    if ( == 0)
                goto INSN_1835DC856
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_1835DC856:

		    if ( == 0)
                goto INSN_1835DC86C
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_1835DC86C:

		    if ( == 0)
                goto INSN_1835DC882
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_1835DC882:
		endif
        

		if ( == 0)
            goto INSN_1835DC997
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1835DC997
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_1835DC997:

		if (item == 0)
            goto INSN_1835DCB0F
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

		if (length3 == 0)
            goto INSN_1835DCA4D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_1835DCA4D:

		if (length3 == 0)
            goto INSN_1835DCA99
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1835DCA99:

		if (length3 == 0)
            goto INSN_1835DCAEB
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1835DCAEB:

		if (length3 == 0)
            goto INSN_1835DCB0F
        endif
		ulong local173 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_1835DCB0F:
		ulong local176 = 0

		if ( == 0)
            goto INSN_1835DD321
        endif
		System.Int32 41 = 41

		[instruction error - managed method being called is null]
		System.Int32 42 = 42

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
            goto INSN_1835DCF56
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_1835DCD56
        endif
		System.Object[] local186 = new System.Object[4]

		if (local186 == 0)
            goto INSN_1835DCBFB
        endif

		if (local186 == 0)
            goto INSN_1835DEAC6
        endif

		INSN_1835DCBFB:
		local186[0] = local186
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1835DCC4F
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_1835DEAE6
        endif

		INSN_1835DCC4F:
		local186[1] = aiMove_Shared_NextWaypoint2

		if (local189 == 0)
            goto INSN_1835DCC9E
        endif

		if (local189 == 0)
            goto INSN_1835DEB06
        endif

		INSN_1835DCC9E:
		local186[2] = local189

		if (local191 == 0)
            goto INSN_1835DCCF1
        endif

		if (local191 == 0)
            goto INSN_1835DEB26
        endif

		INSN_1835DCCF1:
		local186[3] = local191

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local186) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_1835DCD56:
		ulong local196 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local196, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_1835DCF37
        endif
		System.Object[] local199 = new System.Object[4]

		if (local199 == 0)
            goto INSN_1835DCDDC
        endif

		INSN_1835DCDDC:
		local199[0] = local199
		System.Int32 int325 = this.AiMove_Shared_NextWaypoint.y

		if (int325 == 0)
            goto INSN_1835DCE30
        endif

		if (int325 == 0)
            goto INSN_1835DEB66
        endif

		INSN_1835DCE30:
		local199[1] = int325

		if (local202 == 0)
            goto INSN_1835DCE7F
        endif

		if (local202 == 0)
            goto INSN_1835DEB86
        endif

		INSN_1835DCE7F:
		local199[2] = local202

		if (local204 == 0)
            goto INSN_1835DCED2
        endif

		if (local204 == 0)
            goto INSN_1835DEBA6
        endif

		INSN_1835DCED2:
		local199[3] = local204

		System.String string5 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local199) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Int32 int326 = this.AiMove_Shared_NextWaypoint.y

		INSN_1835DCF37:
		ulong local209 = 0

		System.Int32 int327 = netBuffer.WriteRangedInteger(local209, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_1835DCF56:

		if (length3 == 0)
            goto INSN_1835DD321
        endif
		Unity.Mathematics.int2 aiMove_Shared_Waypoint = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint <= 0x3200)
            goto INSN_1835DD121
        endif
		System.Object[] local212 = new System.Object[4]

		if (local212 == 0)
            goto INSN_1835DCFC6
        endif

		if (local212 == 0)
            goto INSN_1835DEBC6
        endif

		INSN_1835DCFC6:
		local212[0] = local212
		Unity.Mathematics.int2 aiMove_Shared_Waypoint2 = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_1835DD01A
        endif

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_1835DEBF2
        endif

		INSN_1835DD01A:
		local212[1] = aiMove_Shared_Waypoint2

		if (local215 == 0)
            goto INSN_1835DD069
        endif

		if (local215 == 0)
            goto INSN_1835DEC12
        endif

		INSN_1835DD069:
		local212[2] = local215

		if (local217 == 0)
            goto INSN_1835DD0BC
        endif

		if (local217 == 0)
            goto INSN_1835DEC32
        endif

		INSN_1835DD0BC:
		local212[3] = local217

		System.String string6 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local212) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_Waypoint3 = this.AiMove_Shared_Waypoint

		INSN_1835DD121:
		ulong local222 = 0

		System.Int32 int328 = netBuffer.WriteRangedInteger(local222, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int329 = this.AiMove_Shared_Waypoint.y

		if (int329 <= 0x3200)
            goto INSN_1835DD302
        endif
		System.Object[] local225 = new System.Object[4]

		if (local225 == 0)
            goto INSN_1835DD1A7
        endif

		if (local225 == 0)
            goto INSN_1835DEC52
        endif

		INSN_1835DD1A7:
		local225[0] = local225
		System.Int32 int3210 = this.AiMove_Shared_Waypoint.y

		if (int3210 == 0)
            goto INSN_1835DD1FB
        endif

		if (int3210 == 0)
            goto INSN_1835DEC72
        endif

		INSN_1835DD1FB:
		local225[1] = int3210

		if (local228 == 0)
            goto INSN_1835DD24A
        endif

		if (local228 == 0)
            goto INSN_1835DEC92
        endif

		INSN_1835DD24A:
		local225[2] = local228

		if (local230 == 0)
            goto INSN_1835DD29D
        endif

		if (local230 == 0)
            goto INSN_1835DECB2
        endif

		INSN_1835DD29D:
		local225[3] = local230

		System.String string7 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local225) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string7) //(Object message)
		System.Int32 int3211 = this.AiMove_Shared_Waypoint.y

		INSN_1835DD302:
		ulong local235 = 0

		System.Int32 int3212 = netBuffer.WriteRangedInteger(local235, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_1835DD321:

		if ( == 0)
            goto INSN_1835DD35E
        endif
		System.Int32 43 = 43

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_1835DD35E
        endif

		netBuffer.Write()

		INSN_1835DD35E:

		if ( == 0)
            goto INSN_1835DD8BA
        endif
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		System.Int32 46 = 46

		[instruction error - managed method being called is null]
		System.Int32 47 = 47

		[instruction error - managed method being called is null]
		length3 = int3212
		System.Int32 48 = 48

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		int3212 = length3

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (int3212 == 0)
            goto INSN_1835DD41F
        endif
		System.Single _Value6 = this.Health_MaxHealth._Value

		netBuffer.Write(_Value6) //(Single source)

		INSN_1835DD41F:

		if (int3212 == 0)
            goto INSN_1835DD665
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local31 > health_MaxRecoveryHealth)
            goto INSN_1835DD448
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_1835DD5F6
        endif

		INSN_1835DD448:
		System.Object[] local254 = new System.Object[4]

		if (local254 == 0)
            goto INSN_1835DD49C
        endif

		if (local254 == 0)
            goto INSN_1835DECD2
        endif

		INSN_1835DD49C:
		local254[0] = local254
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local254 == 0)
            goto INSN_1835DD4F4
        endif

		if (local254 == 0)
            goto INSN_1835DECFE
        endif

		INSN_1835DD4F4:
		local254[1] = local254

		if (local258 == 0)
            goto INSN_1835DD546
        endif

		if (local258 == 0)
            goto INSN_1835DED1E
        endif

		INSN_1835DD546:
		local254[2] = local258

		if (local258 == 0)
            goto INSN_1835DD598
        endif

		if (local258 == 0)
            goto INSN_1835DED3E
        endif

		INSN_1835DD598:
		local254[3] = local258

		System.String string8 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local254) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string8) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_1835DD5F6:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_1835DD60A
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_1835DD60E
        endif

		INSN_1835DD60A:

		INSN_1835DD60E:

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_1835DD621
        endif

		if (local31 <= 100000)
            goto INSN_1835DD624
        endif

		INSN_1835DD621:

		INSN_1835DD624:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 100000, local267) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835DD665:

		if (length3 == 0)
            goto INSN_1835DD67D
        endif

		netBuffer.Write(local31) //(Double source)

		INSN_1835DD67D:

		if (int3212 == 0)
            goto INSN_1835DD8BA
        endif
		System.Single health_Value = this.Health_Value

		if (local31 > health_Value)
            goto INSN_1835DD69D
        endif

		if (health_Value <= 100000)
            goto INSN_1835DD84B
        endif

		INSN_1835DD69D:
		System.Object[] local270 = new System.Object[4]

		if (local270 == 0)
            goto INSN_1835DD6F1
        endif

		if (local270 == 0)
            goto INSN_1835DED5E
        endif

		INSN_1835DD6F1:
		local270[0] = local270
		System.Single health_Value2 = this.Health_Value

		if (local270 == 0)
            goto INSN_1835DD749
        endif

		if (local270 == 0)
            goto INSN_1835DED84
        endif

		INSN_1835DD749:
		local270[1] = local270

		if (local274 == 0)
            goto INSN_1835DD79B
        endif

		if (local274 == 0)
            goto INSN_1835DEDA4
        endif

		INSN_1835DD79B:
		local270[2] = local274

		if (local274 == 0)
            goto INSN_1835DD7ED
        endif

		if (local274 == 0)
            goto INSN_1835DEDC4
        endif

		INSN_1835DD7ED:
		local270[3] = local274

		System.String string9 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local270) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string9) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_1835DD84B:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_1835DD85F
        endif

		if (health_Value3 <= 100000)
            goto INSN_1835DD863
        endif

		INSN_1835DD85F:

		INSN_1835DD863:

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_1835DD876
        endif

		if (local31 <= 100000)
            goto INSN_1835DD879
        endif

		INSN_1835DD876:

		INSN_1835DD879:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 100000, local283) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835DD8BA:

		if ( == 0)
            goto INSN_1835DD8F8
        endif
		System.Int32 49 = 49

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1835DD8F8
        endif
		System.Boolean _Value7 = this.Height_DisableCorrection._Value

		netBuffer.Write(_Value7) //(Boolean value)

		INSN_1835DD8F8:

		if ( == 0)
            goto INSN_1835DD910
        endif
		System.Boolean interactedUpon_Interacting = this.InteractedUpon_Interacting

		netBuffer.Write(interactedUpon_Interacting) //(Boolean value)

		INSN_1835DD910:

		if ( == 0)
            goto INSN_1835DD94E
        endif
		System.Int32 51 = 51

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1835DD94E
        endif
		System.Boolean _Value8 = this.IsSpellControlled_Value._Value

		netBuffer.Write(_Value8) //(Boolean value)

		INSN_1835DD94E:

		if ( == 0)
            goto INSN_1835DDBBF
        endif
		System.Int32 52 = 52

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_1835DDBBF
        endif
		System.Single lifeTime_Duration = this.LifeTime_Duration

		if (local31 > lifeTime_Duration)
            goto INSN_1835DD9A2
        endif

		if (lifeTime_Duration <= 10000)
            goto INSN_1835DDB50
        endif

		INSN_1835DD9A2:
		System.Object[] local297 = new System.Object[4]

		if (local297 == 0)
            goto INSN_1835DD9F6
        endif

		if (local297 == 0)
            goto INSN_1835DEDE4
        endif

		INSN_1835DD9F6:
		local297[0] = local297
		System.Single lifeTime_Duration2 = this.LifeTime_Duration

		if (local297 == 0)
            goto INSN_1835DDA4E
        endif

		if (local297 == 0)
            goto INSN_1835DEE0A
        endif

		INSN_1835DDA4E:
		local297[1] = local297

		if (local301 == 0)
            goto INSN_1835DDAA0
        endif

		if (local301 == 0)
            goto INSN_1835DEE2A
        endif

		INSN_1835DDAA0:
		local297[2] = local301

		if (local301 == 0)
            goto INSN_1835DDAF2
        endif

		if (local301 == 0)
            goto INSN_1835DEE4A
        endif

		INSN_1835DDAF2:
		local297[3] = local301

		System.String string10 = System.String.Format("Synced Float '(float)LifeTime_Duration' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local297) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string10) //(Object message)
		System.Single lifeTime_Duration3 = this.LifeTime_Duration

		INSN_1835DDB50:
		lifeTime_Duration2 = lifeTime_Duration3

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_1835DDB64
        endif

		if (lifeTime_Duration3 <= 10000)
            goto INSN_1835DDB68
        endif

		INSN_1835DDB64:

		INSN_1835DDB68:

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_1835DDB7B
        endif

		if (local31 <= 10000)
            goto INSN_1835DDB7E
        endif

		INSN_1835DDB7B:

		INSN_1835DDB7E:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 10000, local310) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835DDBBF:

		if ( == 0)
            goto INSN_1835DDC38
        endif
		System.Int32 53 = 53

		[instruction error - managed method being called is null]
		System.Int32 54 = 54

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_1835DDC21
        endif
		System.Boolean _Value9 = this.MapCollision_FlyOnly._Value

		netBuffer.Write(_Value9) //(Boolean value)

		INSN_1835DDC21:

		if (string10 == 0)
            goto INSN_1835DDC38
        endif
		System.Boolean _Value10 = this.MapCollision_IsActive._Value

		netBuffer.Write(_Value10) //(Boolean value)

		INSN_1835DDC38:

		if ( == 0)
            goto INSN_1835DDCB2
        endif
		System.Int32 55 = 55

		[instruction error - managed method being called is null]
		System.Int32 56 = 56

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_1835DDC9A
        endif
		System.Boolean _Value11 = this.Movement_CanMove._Value

		netBuffer.Write(_Value11) //(Boolean value)

		INSN_1835DDC9A:

		if (string10 == 0)
            goto INSN_1835DDCB2
        endif
		System.Single _Value12 = this.Movement_Speed._Value

		netBuffer.Write(_Value12) //(Single source)

		INSN_1835DDCB2:

		if ( == 0)
            goto INSN_1835DE0D7
        endif
		System.Int32 57 = 57

		[instruction error - managed method being called is null]
		System.Int32 58 = 58

		[instruction error - managed method being called is null]
		System.Int32 59 = 59

		[instruction error - managed method being called is null]
		System.Int32 60 = 60

		[instruction error - managed method being called is null]
		System.Int32 61 = 61

		[instruction error - managed method being called is null]
		System.Int32 62 = 62

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_1835DDDA9
        endif

		netBuffer.Write(_Value12) //(Double source)

		INSN_1835DDDA9:

		if (string10 == 0)
            goto INSN_1835DDDED
        endif

		ProjectM.Network.NetworkSync.WriteDirection2D()

		INSN_1835DDDED:

		if (string10 == 0)
            goto INSN_1835DE033
        endif
		System.Single networkInterpolated_Shared_ServerMoveVelocity = this.NetworkInterpolated_Shared_ServerMoveVelocity

		if (local31 > networkInterpolated_Shared_ServerMoveVelocity)
            goto INSN_1835DDE16
        endif

		if (networkInterpolated_Shared_ServerMoveVelocity <= 15)
            goto INSN_1835DDFC4
        endif

		INSN_1835DDE16:
		System.Object[] local342 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		if (local342 == 0)
            goto INSN_1835DDE6C
        endif

		if (local342 == 0)
            goto INSN_1835DEE6A
        endif

		INSN_1835DDE6C:
		local342[0] = local342
		System.Single networkInterpolated_Shared_ServerMoveVelocity2 = this.NetworkInterpolated_Shared_ServerMoveVelocity

		if (local342 == 0)
            goto INSN_1835DDEC4
        endif

		if (local342 == 0)
            goto INSN_1835DEE90
        endif

		INSN_1835DDEC4:
		local342[1] = local342

		if (local346 == 0)
            goto INSN_1835DDF16
        endif

		if (local346 == 0)
            goto INSN_1835DEEB0
        endif

		INSN_1835DDF16:
		local342[2] = local346

		if (local347 == 0)
            goto INSN_1835DDF66
        endif

		if (local347 == 0)
            goto INSN_1835DEED0
        endif

		INSN_1835DDF66:
		local342[3] = local347

		System.String string11 = System.String.Format("Synced Float '(float)NetworkInterpolated_Shared_ServerMoveVelocity' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local342) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string11) //(Object message)
		System.Single networkInterpolated_Shared_ServerMoveVelocity3 = this.NetworkInterpolated_Shared_ServerMoveVelocity

		INSN_1835DDFC4:
		networkInterpolated_Shared_ServerMoveVelocity2 = networkInterpolated_Shared_ServerMoveVelocity3

		[instruction error - managed method being called is null]

		if (string11 != 0)
            goto INSN_1835DDFD8
        endif

		if (networkInterpolated_Shared_ServerMoveVelocity3 <= 15)
            goto INSN_1835DDFDC
        endif

		INSN_1835DDFD8:

		INSN_1835DDFDC:

		[instruction error - managed method being called is null]

		if (string11 != 0)
            goto INSN_1835DDFEF
        endif

		if (local31 <= 15)
            goto INSN_1835DDFF2
        endif

		INSN_1835DDFEF:

		INSN_1835DDFF2:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 15, local355) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835DE033:

		if (string10 == 0)
            goto INSN_1835DE05E
        endif

		netBuffer.Write()
		System.Single single = this.NetworkInterpolated_Shared_ServerPosition.y

		netBuffer.Write(single) //(Single source)

		INSN_1835DE05E:

		if ( == 0)
            goto INSN_1835DE098
        endif
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteQuaternion2D()

		INSN_1835DE098:

		if ( == 0)
            goto INSN_1835DE0C5
        endif

		netBuffer.Write()
		System.Single single2 = this.NetworkInterpolated_Shared_ServerVelocity.y

		netBuffer.Write(single2) //(Single source)

		INSN_1835DE0C5:
		System.Boolean networkInterpolated_Shared_Simulate = this.NetworkInterpolated_Shared_Simulate

		netBuffer.Write(networkInterpolated_Shared_Simulate) //(Boolean value)

		INSN_1835DE0D7:

		if ( == 0)
            goto INSN_1835DE18E
        endif
		System.Int32 64 = 64

		[instruction error - managed method being called is null]
		System.Int32 65 = 65

		[instruction error - managed method being called is null]
		System.Int32 66 = 66

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string11 == 0)
            goto INSN_1835DE161
        endif
		System.Boolean _Value13 = this.Stealthable_IsStealthed._Value

		netBuffer.Write(_Value13) //(Boolean value)

		INSN_1835DE161:

		INSN_1835DE18E:

		if ( == 0)
            goto INSN_1835DE5A1
        endif
		System.Int32 67 = 67

		[instruction error - managed method being called is null]
		System.Int32 68 = 68

		[instruction error - managed method being called is null]
		System.Int32 69 = 69

		[instruction error - managed method being called is null]
		System.Int32 70 = 70

		[instruction error - managed method being called is null]
		System.Int32 71 = 71

		[instruction error - managed method being called is null]
		System.Int32 72 = 72

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string11 == 0)
            goto INSN_1835DE2C4
        endif
		ulong local389 = 0
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteDirection2D()

		INSN_1835DE2C4:

		if (string11 == 0)
            goto INSN_1835DE2DD
        endif
		System.Boolean _Value14 = this.TargetDirection_CanRotate._Value

		netBuffer.Write(_Value14) //(Boolean value)

		INSN_1835DE2DD:

		if (string11 == 0)
            goto INSN_1835DE51D
        endif
		System.Single targetDirection_DefaultRotationSpeed = this.TargetDirection_DefaultRotationSpeed

		if (local31 > targetDirection_DefaultRotationSpeed)
            goto INSN_1835DE306
        endif

		if (targetDirection_DefaultRotationSpeed <= 5000)
            goto INSN_1835DE4B4
        endif

		INSN_1835DE306:
		System.Object[] local395 = new System.Object[4]

		if (local395 == 0)
            goto INSN_1835DE35A
        endif

		if (local395 == 0)
            goto INSN_1835DEEF6
        endif

		INSN_1835DE35A:
		local395[0] = local395
		System.Single targetDirection_DefaultRotationSpeed2 = this.TargetDirection_DefaultRotationSpeed

		if (local395 == 0)
            goto INSN_1835DE3B2
        endif

		if (local395 == 0)
            goto INSN_1835DEF16
        endif

		INSN_1835DE3B2:
		local395[1] = local395

		if (local399 == 0)
            goto INSN_1835DE404
        endif

		if (local399 == 0)
            goto INSN_1835DEF36
        endif

		INSN_1835DE404:
		local395[2] = local399

		if (local399 == 0)
            goto INSN_1835DE456
        endif

		if (local399 == 0)
            goto INSN_1835DEF56
        endif

		INSN_1835DE456:
		local395[3] = local399

		System.String string12 = System.String.Format("Synced Float '(float)TargetDirection_DefaultRotationSpeed' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local395) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string12) //(Object message)
		System.Single targetDirection_DefaultRotationSpeed3 = this.TargetDirection_DefaultRotationSpeed

		INSN_1835DE4B4:
		targetDirection_DefaultRotationSpeed2 = targetDirection_DefaultRotationSpeed3

		System.Boolean isNaN = System.Single.IsNaN(targetDirection_DefaultRotationSpeed2) //(Single f)

		if (isNaN != False)
            goto INSN_1835DE4C8
        endif

		if (targetDirection_DefaultRotationSpeed3 <= 5000)
            goto INSN_1835DE4CC
        endif

		INSN_1835DE4C8:

		INSN_1835DE4CC:
		ulong local407 = 0

		System.Boolean isNaN2 = System.Single.IsNaN(5000) //(Single f)

		if (isNaN2 != False)
            goto INSN_1835DE4DF
        endif

		if (local31 <= 5000)
            goto INSN_1835DE4E2
        endif

		INSN_1835DE4DF:

		INSN_1835DE4E2:
		ulong local409 = 0

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 5000, local409) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1835DE51D:

		if (string11 == 0)
            goto INSN_1835DE570
        endif
		ulong local412 = 0
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteDirection2D(netBuffer, local407, 12, local412) //(NetBufferOut& netBuffer, float2& direction, Int32 numOfBits, Boolean canBeZero)

		INSN_1835DE570:

		if ( == 0)
            goto INSN_1835DE588
        endif
		System.Boolean _Value15 = this.TargetDirection_ForceRotateTowardsMovement._Value

		netBuffer.Write(_Value15) //(Boolean value)

		INSN_1835DE588:

		if ( == 0)
            goto INSN_1835DE5A1
        endif
		System.Boolean _Value16 = this.TargetDirection_RotateTowardsMouse._Value

		netBuffer.Write(_Value16) //(Boolean value)

		INSN_1835DE5A1:

		if ( == 0)
            goto INSN_1835DE61A
        endif
		System.Int32 73 = 73

		[instruction error - managed method being called is null]

		netBuffer.Write(isNaN2) //(Boolean value)

		if (isNaN2 == False)
            goto INSN_1835DE61A
        endif
		ProjectM.Network.NetworkId team_Value = this.Team_Value

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, team_Value) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_1835DE61A:

		if ( == 0)
            goto INSN_1835DE667
        endif
		System.Int32 74 = 74

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean7) //(Boolean value)

		if (boolean7 == False)
            goto INSN_1835DE667
        endif

		System.Int32 int3213 = netBuffer.WriteRangedInteger()

		INSN_1835DE667:

		if ( == 0)
            goto INSN_1835DE87D
        endif
		System.Int32 75 = 75

		[instruction error - managed method being called is null]

		netBuffer.Write(int3213) //(Boolean value)

		if (int3213 == 0)
            goto INSN_1835DE87D
        endif
		System.Int32 unitLevel_Level = this.UnitLevel_Level

		if (unitLevel_Level <= 200)
            goto INSN_1835DE85A
        endif
		System.Object[] local432 = new System.Object[4]

		if (local432 == 0)
            goto INSN_1835DE708
        endif

		if (local432 == 0)
            goto INSN_1835DEF76
        endif

		INSN_1835DE708:
		local432[0] = local432
		System.Int32 unitLevel_Level2 = this.UnitLevel_Level

		if (unitLevel_Level2 == 0)
            goto INSN_1835DE75A
        endif

		if (unitLevel_Level2 == 0)
            goto INSN_1835DEF9C
        endif

		INSN_1835DE75A:
		local432[1] = unitLevel_Level2

		if (local436 == 0)
            goto INSN_1835DE7AC
        endif

		if (local436 == 0)
            goto INSN_1835DEFBC
        endif

		INSN_1835DE7AC:
		local432[2] = local436

		if (local438 == 0)
            goto INSN_1835DE7FB
        endif

		if (local438 == 0)
            goto INSN_1835DEFDC
        endif

		INSN_1835DE7FB:
		local432[3] = local438

		System.String string13 = System.String.Format("Synced Integer '(int)UnitLevel_Level' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local432) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string13) //(Object message)
		System.Int32 unitLevel_Level3 = this.UnitLevel_Level

		INSN_1835DE85A:
		ulong local445 = 0

		System.Int32 int3214 = netBuffer.WriteRangedInteger(local445, 200, 200) //(Int32 min, Int32 max, Int32 value)

		INSN_1835DE87D:

		if ( == 0)
            goto INSN_1835DE8F7
        endif
		System.Int32 76 = 76

		[instruction error - managed method being called is null]
		System.Int32 77 = 77

		[instruction error - managed method being called is null]

		netBuffer.Write(int3214) //(Boolean value)

		netBuffer.Write(int3214) //(Boolean value)

		if (int3214 == 0)
            goto INSN_1835DE8DF
        endif
		System.Boolean _Value17 = this.Vision_FlyingHeightVision._Value

		netBuffer.Write(_Value17) //(Boolean value)

		INSN_1835DE8DF:

		if (int3214 == 0)
            goto INSN_1835DE8F7
        endif
		System.Single _Value18 = this.Vision_Range._Value

		netBuffer.Write(_Value18) //(Single source)

		INSN_1835DE8F7:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_adbcfbdeged
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 19 = 19
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 18 = 18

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
                goto INSN_1835DABC5
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835DABC5:

		    if (boolean3 == False)
                goto INSN_1835DAC26
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local72 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835DAC26:
		    ulong local73 = 0

		    if (boolean4 == False)
                goto INSN_1835DAC3E
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1835DAC3E:

		    if ( == 0)
                goto INSN_1835DAC89
            endif
		    ulong local76 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local76, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_1835DAC89:

		    if ( == 0)
                goto INSN_1835DACB9
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_1835DACB9:

		    if ( == 0)
                goto INSN_1835DACFC
            endif
		    ulong local83 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local83, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_1835DACFC:

		    if ( == 0)
                goto INSN_1835DAD10
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_1835DAD10:

		    if ( == 0)
                goto INSN_1835DAD3F
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_1835DAD3F:

		    if ( == 0)
                goto INSN_1835DAD82
            endif
		    ulong local90 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local90, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_1835DAD82:

		    if ( == 0)
                goto INSN_1835DADDF
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1835DADDF:

		    if ( == 0)
                goto INSN_1835DADF3
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_1835DADF3:

		    if ( == 0)
                goto INSN_1835DAE07
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_1835DAE07:

		    if ( == 0)
                goto INSN_1835DAE37
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_1835DAE37:

		    if ( == 0)
                goto INSN_1835DAE67
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_1835DAE67:

		    if ( == 0)
                goto INSN_1835DAE97
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_1835DAE97:
		endif
        

		if ( == 0)
            goto INSN_1835DAFA4
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_1835DAFA4
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local124 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local124) //(T elem)
		local5 += 1

		INSN_1835DAFA4:

		if ( == 0)
            goto INSN_1835DB0DD
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1835DAFFD
        endif
		ulong local136 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local136, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_1835DAFFD:

		if (boolean20 == False)
            goto INSN_1835DB05D
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835DB05D:

		if (boolean21 == False)
            goto INSN_1835DB0C0
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1835DB0C0:

		if (boolean22 == False)
            goto INSN_1835DB0DD
        endif
		ulong local149 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local149, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_1835DB0DD:

		if ( == 0)
            goto INSN_1835DB194
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_1835DB15B
        endif
		ulong local160 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local160, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local163 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local163, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_1835DB15B:

		if (boolean24 == False)
            goto INSN_1835DB194
        endif
		ulong local166 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local166, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local169 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local169, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_1835DB194:

		if ( == 0)
            goto INSN_1835DB1D7
        endif

		System.Boolean boolean27 = netBuffer.ReadBoolean()

		if (boolean27 == False)
            goto INSN_1835DB1D7
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_1835DB1D7:

		if ( == 0)
            goto INSN_1835DB30E
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()
		boolean23 = boolean28

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean24 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		boolean21 = boolean30

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean22 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		this.Health_IsDead = boolean32

		if (boolean23 == False)
            goto INSN_1835DB25C
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.Health_MaxHealth._Identifier = _Identifier5

		INSN_1835DB25C:

		if (boolean24 == False)
            goto INSN_1835DB2AD
        endif
		ulong local192 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local192, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single9

		INSN_1835DB2AD:

		if (boolean21 == False)
            goto INSN_1835DB2C5
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_1835DB2C5:

		if (boolean22 == False)
            goto INSN_1835DB30E
        endif
		ulong local197 = 0

		System.Single single10 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local197, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single10

		INSN_1835DB30E:

		if ( == 0)
            goto INSN_1835DB345
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()

		if (boolean33 == False)
            goto INSN_1835DB345
        endif

		System.Boolean boolean34 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean34) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool2

		INSN_1835DB345:

		if ( == 0)
            goto INSN_1835DB35C
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()
		this.InteractedUpon_Interacting = boolean35

		INSN_1835DB35C:

		if ( == 0)
            goto INSN_1835DB38B
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		if (boolean36 == False)
            goto INSN_1835DB38B
        endif

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean37) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool3

		INSN_1835DB38B:

		if ( == 0)
            goto INSN_1835DB3E8
        endif

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		if (boolean38 == False)
            goto INSN_1835DB3E8
        endif
		ulong local215 = 0

		System.Single single11 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local215, 10000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.LifeTime_Duration = single11

		INSN_1835DB3E8:

		if ( == 0)
            goto INSN_1835DB447
        endif

		System.Boolean boolean39 = netBuffer.ReadBoolean()
		boolean23 = boolean39

		System.Boolean boolean40 = netBuffer.ReadBoolean()
		boolean24 = boolean40

		if (boolean23 == False)
            goto INSN_1835DB427
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean41) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool4

		INSN_1835DB427:

		if (boolean24 == False)
            goto INSN_1835DB447
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean42) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool5

		INSN_1835DB447:

		if ( == 0)
            goto INSN_1835DB4BB
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()
		boolean23 = boolean43

		System.Boolean boolean44 = netBuffer.ReadBoolean()
		boolean24 = boolean44

		if (boolean23 == False)
            goto INSN_1835DB486
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean45) //(Boolean value)
		this.Movement_CanMove = modifiableBool6

		INSN_1835DB486:

		if (boolean24 == False)
            goto INSN_1835DB4BB
        endif

		System.Single single12 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.Movement_Speed._Identifier = _Identifier6

		INSN_1835DB4BB:

		if ( == 0)
            goto INSN_1835DB679
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()
		boolean23 = boolean46

		System.Boolean boolean47 = netBuffer.ReadBoolean()
		boolean24 = boolean47

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		boolean21 = boolean48

		System.Boolean boolean49 = netBuffer.ReadBoolean()
		boolean22 = boolean49

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		System.Boolean boolean51 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1835DB52C
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_1835DB52C:

		if (boolean24 == False)
            goto INSN_1835DB581
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single12

		INSN_1835DB581:

		if (boolean21 == False)
            goto INSN_1835DB5CF
        endif
		ulong local259 = 0

		System.Single single13 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local259, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single13

		INSN_1835DB5CF:

		if (boolean22 == False)
            goto INSN_1835DB5FA
        endif

		System.Single single14 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single14

		System.Single single15 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single15

		INSN_1835DB5FA:

		if ( == 0)
            goto INSN_1835DB63C
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant197

		INSN_1835DB63C:

		if ( == 0)
            goto INSN_1835DB668
        endif

		System.Single single16 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single16

		System.Single single17 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single17

		INSN_1835DB668:

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean52

		INSN_1835DB679:

		if ( == 0)
            goto INSN_1835DB71E
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean23 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean24 = boolean54

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean21 = boolean55

		if (boolean23 == False)
            goto INSN_1835DB6CA
        endif

		System.Boolean boolean56 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean56) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool7

		INSN_1835DB6CA:

		if (boolean24 == False)
            goto INSN_1835DB6EA
        endif

		System.Boolean boolean57 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean57) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool8

		INSN_1835DB6EA:

		if (boolean21 == False)
            goto INSN_1835DB71E
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.Stealthable_StealthBushId._Identifier = int3214

		INSN_1835DB71E:

		if ( == 0)
            goto INSN_1835DB8CE
        endif

		System.Boolean boolean58 = netBuffer.ReadBoolean()
		boolean23 = boolean58

		System.Boolean boolean59 = netBuffer.ReadBoolean()
		boolean24 = boolean59

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		boolean21 = boolean60

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean22 = boolean61

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_1835DB7CC
        endif
		ulong local304 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local304) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single17
		this.TargetDirection_AimDirection.z = local259

		INSN_1835DB7CC:

		if (boolean24 == False)
            goto INSN_1835DB7EC
        endif

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean64) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool9

		INSN_1835DB7EC:

		if (boolean21 == False)
            goto INSN_1835DB837
        endif
		ulong local310 = 0
		ulong local311 = 0

		System.Single single18 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local311, 5000, local310) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single18

		INSN_1835DB837:

		if (boolean22 == False)
            goto INSN_1835DB88C
        endif
		ulong local315 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local315) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single18
		this.TargetDirection_Direction.z = local311

		INSN_1835DB88C:

		if ( == 0)
            goto INSN_1835DB8AD
        endif

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean65) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool10

		INSN_1835DB8AD:

		if ( == 0)
            goto INSN_1835DB8CE
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean66) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool11

		INSN_1835DB8CE:

		if ( == 0)
            goto INSN_1835DB950
        endif

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		if (boolean67 == False)
            goto INSN_1835DB950
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'199' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_1835DB950:

		if ( == 0)
            goto INSN_1835DB986
        endif

		System.Boolean boolean68 = netBuffer.ReadBoolean()

		if (boolean68 == False)
            goto INSN_1835DB986
        endif
		ulong local336 = 0

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local336, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3215

		INSN_1835DB986:

		if ( == 0)
            goto INSN_1835DB9B4
        endif

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		if (boolean69 == False)
            goto INSN_1835DB9B4
        endif
		ulong local341 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local341, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3216

		INSN_1835DB9B4:

		if ( == 0)
            goto INSN_1835DBA28
        endif

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		System.Boolean boolean71 = netBuffer.ReadBoolean()

		if (boolean70 == False)
            goto INSN_1835DB9F3
        endif

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean72) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool12

		INSN_1835DB9F3:

		if (boolean71 == False)
            goto INSN_1835DBA28
        endif

		System.Single single19 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.Vision_Range._Identifier = _Identifier7

		INSN_1835DBA28:
		return


