Type: Snapshot_hcccgghhj


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hcccgghhj
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 85 = 85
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
                goto INSN_184EBC973
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_184EBC973:

		    if (item == 0)
                goto INSN_184EBC9BF
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_184EBC9BF:

		    if (item == 0)
                goto INSN_184EBC9D4
            endif

		    netBuffer.Write()

		    INSN_184EBC9D4:

		    if ( == 0)
                goto INSN_184EBCC13
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local31 > abilityBar_Shared_CastTime)
                goto INSN_184EBC9FB
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_184EBCBA3
            endif

		    INSN_184EBC9FB:
		    System.Object[] local75 = new System.Object[4]

		    if (local75 == 0)
                goto INSN_184EBCA4F
            endif

		    if (local75 == 0)
                goto INSN_184EBF1C8
            endif

		    INSN_184EBCA4F:
		    local75[0] = local75
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local75 == 0)
                goto INSN_184EBCAA4
            endif

		    if (local75 == 0)
                goto INSN_184EBF1E8
            endif

		    INSN_184EBCAA4:
		    local75[1] = local75

		    if (local79 == 0)
                goto INSN_184EBCAF6
            endif

		    if (local79 == 0)
                goto INSN_184EBF208
            endif

		    INSN_184EBCAF6:
		    local75[2] = local79

		    if (local79 == 0)
                goto INSN_184EBCB48
            endif

		    if (local79 == 0)
                goto INSN_184EBF228
            endif

		    INSN_184EBCB48:
		    local75[3] = local79

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local75) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_184EBCBA3:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184EBCBB7
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_184EBCBBB
            endif

		    INSN_184EBCBB7:

		    INSN_184EBCBBB:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_184EBCBCE
            endif

		    if (local31 <= 10)
                goto INSN_184EBCBD1
            endif

		    INSN_184EBCBCE:
		    ulong local87 = 0

		    INSN_184EBCBD1:
		    ulong local88 = 0
		    ulong local89 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local87, local89, 10, local90) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184EBCC13:
		    ulong local91 = 0

		    if ( == 0)
                goto INSN_184EBCC2D
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_184EBCC2D:

		    if ( == 0)
                goto INSN_184EBCE5F
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local31 > abilityBar_Shared_GlobalCooldown)
                goto INSN_184EBCC4C
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_184EBCDF4
            endif

		    INSN_184EBCC4C:
		    System.Object[] local95 = new System.Object[4]

		    if (local95 == 0)
                goto INSN_184EBCCA0
            endif

		    if (local95 == 0)
                goto INSN_184EBF24E
            endif

		    INSN_184EBCCA0:
		    local95[0] = local95
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local95 == 0)
                goto INSN_184EBCCF5
            endif

		    if (local95 == 0)
                goto INSN_184EBF26E
            endif

		    INSN_184EBCCF5:
		    local95[1] = local95

		    if (local99 == 0)
                goto INSN_184EBCD47
            endif

		    if (local99 == 0)
                goto INSN_184EBF28E
            endif

		    INSN_184EBCD47:
		    local95[2] = local99

		    if (local99 == 0)
                goto INSN_184EBCD99
            endif

		    if (local99 == 0)
                goto INSN_184EBF2AE
            endif

		    INSN_184EBCD99:
		    local95[3] = local99

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local95) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_184EBCDF4:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184EBCE08
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_184EBCE0C
            endif

		    INSN_184EBCE08:

		    INSN_184EBCE0C:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_184EBCE1F
            endif

		    if (local31 <= 10)
                goto INSN_184EBCE22
            endif

		    INSN_184EBCE1F:
		    ulong local107 = 0

		    INSN_184EBCE22:
		    ulong local108 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local107, local108, 10, local109) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184EBCE5F:

		    if ( == 0)
                goto INSN_184EBCE74
            endif

		    netBuffer.Write()

		    INSN_184EBCE74:

		    if ( == 0)
                goto INSN_184EBCE89
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_184EBCE89:

		    if ( == 0)
                goto INSN_184EBD0BB
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local31 > abilityBar_Shared_PostCastTime)
                goto INSN_184EBCEA8
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_184EBD050
            endif

		    INSN_184EBCEA8:
		    System.Object[] local115 = new System.Object[4]

		    if (local115 == 0)
                goto INSN_184EBCEFC
            endif

		    if (local115 == 0)
                goto INSN_184EBF2CE
            endif

		    INSN_184EBCEFC:
		    local115[0] = local115
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local115 == 0)
                goto INSN_184EBCF51
            endif

		    if (local115 == 0)
                goto INSN_184EBF2F4
            endif

		    INSN_184EBCF51:
		    local115[1] = local115

		    if (local119 == 0)
                goto INSN_184EBCFA3
            endif

		    if (local119 == 0)
                goto INSN_184EBF314
            endif

		    INSN_184EBCFA3:
		    local115[2] = local119

		    if (local119 == 0)
                goto INSN_184EBCFF5
            endif

		    if (local119 == 0)
                goto INSN_184EBF334
            endif

		    INSN_184EBCFF5:
		    local115[3] = local119

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local115) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_184EBD050:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184EBD064
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_184EBD068
            endif

		    INSN_184EBD064:

		    INSN_184EBD068:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_184EBD07B
            endif

		    if (local31 <= 10)
                goto INSN_184EBD07E
            endif

		    INSN_184EBD07B:
		    ulong local127 = 0

		    INSN_184EBD07E:
		    ulong local128 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local127, local128, 10, local129) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_184EBD0BB:

		    if ( == 0)
                goto INSN_184EBD109
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_184EBD109:

		    if ( == 0)
                goto INSN_184EBD11E
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_184EBD11E:

		    if ( == 0)
                goto INSN_184EBD133
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_184EBD133:

		    if ( == 0)
                goto INSN_184EBD14A
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_184EBD14A:

		    if ( == 0)
                goto INSN_184EBD161
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_184EBD161:

		    if ( == 0)
                goto INSN_184EBD178
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_184EBD178:
		endif
        

		if ( == 0)
            goto INSN_184EBD287
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_184EBD287
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local6 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_184EBD287:

		if (item == 0)
            goto INSN_184EBD3FF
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
            goto INSN_184EBD33D
        endif
		System.Int32 1 = 1

		System.Int32 int32 = netBuffer.WriteRangedInteger()

		INSN_184EBD33D:

		if (length3 == 0)
            goto INSN_184EBD389
        endif
		ProjectM.Network.NetworkId aggroConsumer_AggroTarget = this.AggroConsumer_AggroTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AggroTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_184EBD389:

		if (length3 == 0)
            goto INSN_184EBD3DB
        endif
		ProjectM.Network.NetworkId aggroConsumer_AlertTarget = this.AggroConsumer_AlertTarget

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, aggroConsumer_AlertTarget) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_184EBD3DB:

		if (length3 == 0)
            goto INSN_184EBD3FF
        endif
		ulong local173 = 0
		System.Int32 2 = 2

		System.Int32 int322 = netBuffer.WriteRangedInteger()

		INSN_184EBD3FF:
		ulong local176 = 0

		if ( == 0)
            goto INSN_184EBDC11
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
            goto INSN_184EBD846
        endif
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint <= 0x3200)
            goto INSN_184EBD646
        endif
		System.Object[] local186 = new System.Object[4]

		if (local186 == 0)
            goto INSN_184EBD4EB
        endif

		if (local186 == 0)
            goto INSN_184EBF35A
        endif

		INSN_184EBD4EB:
		local186[0] = local186
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint2 = this.AiMove_Shared_NextWaypoint

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184EBD53F
        endif

		if (aiMove_Shared_NextWaypoint2 == 0)
            goto INSN_184EBF37A
        endif

		INSN_184EBD53F:
		local186[1] = aiMove_Shared_NextWaypoint2

		if (local189 == 0)
            goto INSN_184EBD58E
        endif

		if (local189 == 0)
            goto INSN_184EBF39A
        endif

		INSN_184EBD58E:
		local186[2] = local189

		if (local191 == 0)
            goto INSN_184EBD5E1
        endif

		if (local191 == 0)
            goto INSN_184EBF3BA
        endif

		INSN_184EBD5E1:
		local186[3] = local191

		System.String string4 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local186) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_NextWaypoint3 = this.AiMove_Shared_NextWaypoint

		INSN_184EBD646:
		ulong local196 = 0

		System.Int32 int323 = netBuffer.WriteRangedInteger(local196, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int324 = this.AiMove_Shared_NextWaypoint.y

		if (int324 <= 0x3200)
            goto INSN_184EBD827
        endif
		System.Object[] local199 = new System.Object[4]

		if (local199 == 0)
            goto INSN_184EBD6CC
        endif

		INSN_184EBD6CC:
		local199[0] = local199
		System.Int32 int325 = this.AiMove_Shared_NextWaypoint.y

		if (int325 == 0)
            goto INSN_184EBD720
        endif

		if (int325 == 0)
            goto INSN_184EBF3FA
        endif

		INSN_184EBD720:
		local199[1] = int325

		if (local202 == 0)
            goto INSN_184EBD76F
        endif

		if (local202 == 0)
            goto INSN_184EBF41A
        endif

		INSN_184EBD76F:
		local199[2] = local202

		if (local204 == 0)
            goto INSN_184EBD7C2
        endif

		if (local204 == 0)
            goto INSN_184EBF43A
        endif

		INSN_184EBD7C2:
		local199[3] = local204

		System.String string5 = System.String.Format("Synced Integer '(int)AiMove_Shared_NextWaypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local199) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Int32 int326 = this.AiMove_Shared_NextWaypoint.y

		INSN_184EBD827:
		ulong local209 = 0

		System.Int32 int327 = netBuffer.WriteRangedInteger(local209, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_184EBD846:

		if (length3 == 0)
            goto INSN_184EBDC11
        endif
		Unity.Mathematics.int2 aiMove_Shared_Waypoint = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint <= 0x3200)
            goto INSN_184EBDA11
        endif
		System.Object[] local212 = new System.Object[4]

		if (local212 == 0)
            goto INSN_184EBD8B6
        endif

		if (local212 == 0)
            goto INSN_184EBF45A
        endif

		INSN_184EBD8B6:
		local212[0] = local212
		Unity.Mathematics.int2 aiMove_Shared_Waypoint2 = this.AiMove_Shared_Waypoint

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_184EBD90A
        endif

		if (aiMove_Shared_Waypoint2 == 0)
            goto INSN_184EBF486
        endif

		INSN_184EBD90A:
		local212[1] = aiMove_Shared_Waypoint2

		if (local215 == 0)
            goto INSN_184EBD959
        endif

		if (local215 == 0)
            goto INSN_184EBF4A6
        endif

		INSN_184EBD959:
		local212[2] = local215

		if (local217 == 0)
            goto INSN_184EBD9AC
        endif

		if (local217 == 0)
            goto INSN_184EBF4C6
        endif

		INSN_184EBD9AC:
		local212[3] = local217

		System.String string6 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.x' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local212) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)
		Unity.Mathematics.int2 aiMove_Shared_Waypoint3 = this.AiMove_Shared_Waypoint

		INSN_184EBDA11:
		ulong local222 = 0

		System.Int32 int328 = netBuffer.WriteRangedInteger(local222, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)
		System.Int32 int329 = this.AiMove_Shared_Waypoint.y

		if (int329 <= 0x3200)
            goto INSN_184EBDBF2
        endif
		System.Object[] local225 = new System.Object[4]

		if (local225 == 0)
            goto INSN_184EBDA97
        endif

		if (local225 == 0)
            goto INSN_184EBF4E6
        endif

		INSN_184EBDA97:
		local225[0] = local225
		System.Int32 int3210 = this.AiMove_Shared_Waypoint.y

		if (int3210 == 0)
            goto INSN_184EBDAEB
        endif

		if (int3210 == 0)
            goto INSN_184EBF506
        endif

		INSN_184EBDAEB:
		local225[1] = int3210

		if (local228 == 0)
            goto INSN_184EBDB3A
        endif

		if (local228 == 0)
            goto INSN_184EBF526
        endif

		INSN_184EBDB3A:
		local225[2] = local228

		if (local230 == 0)
            goto INSN_184EBDB8D
        endif

		if (local230 == 0)
            goto INSN_184EBF546
        endif

		INSN_184EBDB8D:
		local225[3] = local230

		System.String string7 = System.String.Format("Synced Integer '(int)AiMove_Shared_Waypoint.y' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local225) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string7) //(Object message)
		System.Int32 int3211 = this.AiMove_Shared_Waypoint.y

		INSN_184EBDBF2:
		ulong local235 = 0

		System.Int32 int3212 = netBuffer.WriteRangedInteger(local235, 0x3200, 0x3200) //(Int32 min, Int32 max, Int32 value)

		INSN_184EBDC11:

		if ( == 0)
            goto INSN_184EBDE00
        endif
		System.Int32 43 = 43

		[instruction error - managed method being called is null]
		System.Int32 44 = 44

		[instruction error - managed method being called is null]
		System.Int32 45 = 45

		[instruction error - managed method being called is null]
		length3 = int3212
		System.Int32 46 = 46

		[instruction error - managed method being called is null]
		System.Int32 47 = 47

		[instruction error - managed method being called is null]
		System.Int32 48 = 48

		[instruction error - managed method being called is null]
		System.Int32 49 = 49

		[instruction error - managed method being called is null]
		System.Int32 50 = 50

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		int3212 = length3

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_184EBDD52
        endif
		System.Single _Value6 = this.DynamicCollision_AgainstPlayers_HardnessThreshold._Value

		netBuffer.Write(_Value6) //(Single source)

		INSN_184EBDD52:

		if (int3212 == 0)
            goto INSN_184EBDD6A
        endif
		System.Single _Value7 = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		netBuffer.Write(_Value7) //(Single source)

		INSN_184EBDD6A:

		if (length3 == 0)
            goto INSN_184EBDD82
        endif
		System.Single _Value8 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		netBuffer.Write(_Value8) //(Single source)

		INSN_184EBDD82:

		if (int3212 == 0)
            goto INSN_184EBDD9A
        endif
		System.Single _Value9 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		netBuffer.Write(_Value9) //(Single source)

		INSN_184EBDD9A:

		if ( == 0)
            goto INSN_184EBDDB3
        endif
		System.Single _Value10 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		netBuffer.Write(_Value10) //(Single source)

		INSN_184EBDDB3:

		if ( == 0)
            goto INSN_184EBDDCD
        endif
		System.Single _Value11 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		netBuffer.Write(_Value11) //(Single source)

		INSN_184EBDDCD:

		if ( == 0)
            goto INSN_184EBDDE7
        endif
		System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)

		INSN_184EBDDE7:

		if ( == 0)
            goto INSN_184EBDE00
        endif
		System.Boolean _Value12 = this.DynamicCollision_IsActive._Value

		netBuffer.Write(_Value12) //(Boolean value)

		INSN_184EBDE00:

		if ( == 0)
            goto INSN_184EBDE3D
        endif
		System.Int32 51 = 51

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		if (int3212 == 0)
            goto INSN_184EBDE3D
        endif

		netBuffer.Write()

		INSN_184EBDE3D:

		if ( == 0)
            goto INSN_184EBE399
        endif
		System.Int32 53 = 53

		[instruction error - managed method being called is null]
		System.Int32 54 = 54

		[instruction error - managed method being called is null]
		System.Int32 55 = 55

		[instruction error - managed method being called is null]
		length3 = int3212
		System.Int32 56 = 56

		[instruction error - managed method being called is null]

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		int3212 = length3

		netBuffer.Write(int3212) //(Boolean value)

		netBuffer.Write(int3212) //(Boolean value)
		System.Boolean health_IsDead = this.Health_IsDead

		netBuffer.Write(health_IsDead) //(Boolean value)

		if (int3212 == 0)
            goto INSN_184EBDEFE
        endif
		System.Single _Value13 = this.Health_MaxHealth._Value

		netBuffer.Write(_Value13) //(Single source)

		INSN_184EBDEFE:

		if (int3212 == 0)
            goto INSN_184EBE144
        endif
		System.Single health_MaxRecoveryHealth = this.Health_MaxRecoveryHealth

		if (local31 > health_MaxRecoveryHealth)
            goto INSN_184EBDF27
        endif

		if (health_MaxRecoveryHealth <= 100000)
            goto INSN_184EBE0D5
        endif

		INSN_184EBDF27:
		System.Object[] local286 = new System.Object[4]

		if (local286 == 0)
            goto INSN_184EBDF7B
        endif

		if (local286 == 0)
            goto INSN_184EBF566
        endif

		INSN_184EBDF7B:
		local286[0] = local286
		System.Single health_MaxRecoveryHealth2 = this.Health_MaxRecoveryHealth

		if (local286 == 0)
            goto INSN_184EBDFD3
        endif

		if (local286 == 0)
            goto INSN_184EBF592
        endif

		INSN_184EBDFD3:
		local286[1] = local286

		if (local290 == 0)
            goto INSN_184EBE025
        endif

		if (local290 == 0)
            goto INSN_184EBF5B2
        endif

		INSN_184EBE025:
		local286[2] = local290

		if (local290 == 0)
            goto INSN_184EBE077
        endif

		if (local290 == 0)
            goto INSN_184EBF5D2
        endif

		INSN_184EBE077:
		local286[3] = local290

		System.String string8 = System.String.Format("Synced Float '(float)Health_MaxRecoveryHealth' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local286) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string8) //(Object message)
		System.Single health_MaxRecoveryHealth3 = this.Health_MaxRecoveryHealth

		INSN_184EBE0D5:
		health_MaxRecoveryHealth2 = health_MaxRecoveryHealth3

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_184EBE0E9
        endif

		if (health_MaxRecoveryHealth3 <= 100000)
            goto INSN_184EBE0ED
        endif

		INSN_184EBE0E9:

		INSN_184EBE0ED:

		[instruction error - managed method being called is null]

		if (string8 != 0)
            goto INSN_184EBE100
        endif

		if (local31 <= 100000)
            goto INSN_184EBE103
        endif

		INSN_184EBE100:

		INSN_184EBE103:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 100000, local299) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EBE144:

		if (length3 == 0)
            goto INSN_184EBE15C
        endif

		netBuffer.Write(local31) //(Double source)

		INSN_184EBE15C:

		if (int3212 == 0)
            goto INSN_184EBE399
        endif
		System.Single health_Value = this.Health_Value

		if (local31 > health_Value)
            goto INSN_184EBE17C
        endif

		if (health_Value <= 100000)
            goto INSN_184EBE32A
        endif

		INSN_184EBE17C:
		System.Object[] local302 = new System.Object[4]

		if (local302 == 0)
            goto INSN_184EBE1D0
        endif

		if (local302 == 0)
            goto INSN_184EBF5F2
        endif

		INSN_184EBE1D0:
		local302[0] = local302
		System.Single health_Value2 = this.Health_Value

		if (local302 == 0)
            goto INSN_184EBE228
        endif

		if (local302 == 0)
            goto INSN_184EBF618
        endif

		INSN_184EBE228:
		local302[1] = local302

		if (local306 == 0)
            goto INSN_184EBE27A
        endif

		if (local306 == 0)
            goto INSN_184EBF638
        endif

		INSN_184EBE27A:
		local302[2] = local306

		if (local306 == 0)
            goto INSN_184EBE2CC
        endif

		if (local306 == 0)
            goto INSN_184EBF658
        endif

		INSN_184EBE2CC:
		local302[3] = local306

		System.String string9 = System.String.Format("Synced Float '(float)Health_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local302) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string9) //(Object message)
		System.Single health_Value3 = this.Health_Value

		INSN_184EBE32A:
		health_Value2 = health_Value3

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_184EBE33E
        endif

		if (health_Value3 <= 100000)
            goto INSN_184EBE342
        endif

		INSN_184EBE33E:

		INSN_184EBE342:

		[instruction error - managed method being called is null]

		if (string9 != 0)
            goto INSN_184EBE355
        endif

		if (local31 <= 100000)
            goto INSN_184EBE358
        endif

		INSN_184EBE355:

		INSN_184EBE358:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 100000, local315) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EBE399:

		if ( == 0)
            goto INSN_184EBE3D7
        endif
		System.Int32 57 = 57

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184EBE3D7
        endif
		System.Boolean _Value14 = this.Height_DisableCorrection._Value

		netBuffer.Write(_Value14) //(Boolean value)

		INSN_184EBE3D7:

		if ( == 0)
            goto INSN_184EBE415
        endif
		System.Int32 58 = 58

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184EBE415
        endif
		System.Byte hybridModelSeed_Seed = this.HybridModelSeed_Seed

		netBuffer.Write(hybridModelSeed_Seed) //(Byte source)

		INSN_184EBE415:

		if ( == 0)
            goto INSN_184EBE453
        endif
		System.Int32 59 = 59

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184EBE453
        endif
		System.Boolean _Value15 = this.IsSpellControlled_Value._Value

		netBuffer.Write(_Value15) //(Boolean value)

		INSN_184EBE453:

		if ( == 0)
            goto INSN_184EBE4CC
        endif
		System.Int32 60 = 60

		[instruction error - managed method being called is null]
		System.Int32 61 = 61

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184EBE4B5
        endif
		System.Boolean _Value16 = this.MapCollision_FlyOnly._Value

		netBuffer.Write(_Value16) //(Boolean value)

		INSN_184EBE4B5:

		if (string9 == 0)
            goto INSN_184EBE4CC
        endif
		System.Boolean _Value17 = this.MapCollision_IsActive._Value

		netBuffer.Write(_Value17) //(Boolean value)

		INSN_184EBE4CC:

		if ( == 0)
            goto INSN_184EBE546
        endif
		System.Int32 62 = 62

		[instruction error - managed method being called is null]
		System.Int32 63 = 63

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184EBE52E
        endif
		System.Boolean _Value18 = this.Movement_CanMove._Value

		netBuffer.Write(_Value18) //(Boolean value)

		INSN_184EBE52E:

		if (string9 == 0)
            goto INSN_184EBE546
        endif
		System.Single _Value19 = this.Movement_Speed._Value

		netBuffer.Write(_Value19) //(Single source)

		INSN_184EBE546:

		if ( == 0)
            goto INSN_184EBE96B
        endif
		System.Int32 64 = 64

		[instruction error - managed method being called is null]
		System.Int32 65 = 65

		[instruction error - managed method being called is null]
		System.Int32 66 = 66

		[instruction error - managed method being called is null]
		System.Int32 67 = 67

		[instruction error - managed method being called is null]
		System.Int32 68 = 68

		[instruction error - managed method being called is null]
		System.Int32 69 = 69

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string9 == 0)
            goto INSN_184EBE63D
        endif

		netBuffer.Write(_Value19) //(Double source)

		INSN_184EBE63D:

		if (string9 == 0)
            goto INSN_184EBE681
        endif

		ProjectM.Network.NetworkSync.WriteDirection2D()

		INSN_184EBE681:

		if (string9 == 0)
            goto INSN_184EBE8C7
        endif
		System.Single networkInterpolated_Shared_ServerMoveVelocity = this.NetworkInterpolated_Shared_ServerMoveVelocity

		if (local31 > networkInterpolated_Shared_ServerMoveVelocity)
            goto INSN_184EBE6AA
        endif

		if (networkInterpolated_Shared_ServerMoveVelocity <= 15)
            goto INSN_184EBE858
        endif

		INSN_184EBE6AA:
		System.Object[] local359 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		if (local359 == 0)
            goto INSN_184EBE700
        endif

		if (local359 == 0)
            goto INSN_184EBF678
        endif

		INSN_184EBE700:
		local359[0] = local359
		System.Single networkInterpolated_Shared_ServerMoveVelocity2 = this.NetworkInterpolated_Shared_ServerMoveVelocity

		if (local359 == 0)
            goto INSN_184EBE758
        endif

		if (local359 == 0)
            goto INSN_184EBF69E
        endif

		INSN_184EBE758:
		local359[1] = local359

		if (local363 == 0)
            goto INSN_184EBE7AA
        endif

		if (local363 == 0)
            goto INSN_184EBF6BE
        endif

		INSN_184EBE7AA:
		local359[2] = local363

		if (local364 == 0)
            goto INSN_184EBE7FA
        endif

		if (local364 == 0)
            goto INSN_184EBF6DE
        endif

		INSN_184EBE7FA:
		local359[3] = local364

		System.String string10 = System.String.Format("Synced Float '(float)NetworkInterpolated_Shared_ServerMoveVelocity' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local359) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string10) //(Object message)
		System.Single networkInterpolated_Shared_ServerMoveVelocity3 = this.NetworkInterpolated_Shared_ServerMoveVelocity

		INSN_184EBE858:
		networkInterpolated_Shared_ServerMoveVelocity2 = networkInterpolated_Shared_ServerMoveVelocity3

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_184EBE86C
        endif

		if (networkInterpolated_Shared_ServerMoveVelocity3 <= 15)
            goto INSN_184EBE870
        endif

		INSN_184EBE86C:

		INSN_184EBE870:

		[instruction error - managed method being called is null]

		if (string10 != 0)
            goto INSN_184EBE883
        endif

		if (local31 <= 15)
            goto INSN_184EBE886
        endif

		INSN_184EBE883:

		INSN_184EBE886:

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local31, local31, 15, local372) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_184EBE8C7:

		if (string9 == 0)
            goto INSN_184EBE8F2
        endif

		netBuffer.Write()
		System.Single single = this.NetworkInterpolated_Shared_ServerPosition.y

		netBuffer.Write(single) //(Single source)

		INSN_184EBE8F2:

		if ( == 0)
            goto INSN_184EBE92C
        endif
		System.Int32 12 = 12

		ProjectM.Network.NetworkSync.WriteQuaternion2D()

		INSN_184EBE92C:

		if ( == 0)
            goto INSN_184EBE959
        endif

		netBuffer.Write()
		System.Single single2 = this.NetworkInterpolated_Shared_ServerVelocity.y

		netBuffer.Write(single2) //(Single source)

		INSN_184EBE959:
		System.Boolean networkInterpolated_Shared_Simulate = this.NetworkInterpolated_Shared_Simulate

		netBuffer.Write(networkInterpolated_Shared_Simulate) //(Boolean value)

		INSN_184EBE96B:

		if ( == 0)
            goto INSN_184EBEA22
        endif
		System.Int32 71 = 71

		[instruction error - managed method being called is null]
		System.Int32 72 = 72

		[instruction error - managed method being called is null]
		System.Int32 73 = 73

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string10 == 0)
            goto INSN_184EBE9F5
        endif
		System.Boolean _Value20 = this.Stealthable_IsStealthed._Value

		netBuffer.Write(_Value20) //(Boolean value)

		INSN_184EBE9F5:

		if (string10 == 0)
            goto INSN_184EBEA0C
        endif
		System.Boolean _Value21 = this.Stealthable_ModelInvisible._Value

		netBuffer.Write(_Value21) //(Boolean value)

		INSN_184EBEA0C:

		if (string10 == 0)
            goto INSN_184EBEA22
        endif
		System.Int32 _Value22 = this.Stealthable_StealthBushId._Value

		netBuffer.Write(_Value22) //(Int32 source)

		INSN_184EBEA22:

		if ( == 0)
            goto INSN_184EBEE35
        endif
		System.Int32 74 = 74

		[instruction error - managed method being called is null]
		System.Int32 75 = 75

		[instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_hcccgghhj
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
                goto INSN_184EBB325
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EBB325:

		    if (boolean3 == False)
                goto INSN_184EBB386
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local72 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EBB386:
		    ulong local73 = 0

		    if (boolean4 == False)
                goto INSN_184EBB39E
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_184EBB39E:

		    if ( == 0)
                goto INSN_184EBB3E9
            endif
		    ulong local76 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local76, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_184EBB3E9:

		    if ( == 0)
                goto INSN_184EBB419
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_184EBB419:

		    if ( == 0)
                goto INSN_184EBB45C
            endif
		    ulong local83 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local83, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_184EBB45C:

		    if ( == 0)
                goto INSN_184EBB470
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_184EBB470:

		    if ( == 0)
                goto INSN_184EBB49F
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_184EBB49F:

		    if ( == 0)
                goto INSN_184EBB4E2
            endif
		    ulong local90 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local90, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_184EBB4E2:

		    if ( == 0)
                goto INSN_184EBB53F
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_184EBB53F:

		    if ( == 0)
                goto INSN_184EBB553
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_184EBB553:

		    if ( == 0)
                goto INSN_184EBB567
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_184EBB567:

		    if ( == 0)
                goto INSN_184EBB597
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_184EBB597:

		    if ( == 0)
                goto INSN_184EBB5C7
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_184EBB5C7:

		    if ( == 0)
                goto INSN_184EBB5F7
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_184EBB5F7:
		endif
        

		if ( == 0)
            goto INSN_184EBB704
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_184EBB704
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local124 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local124) //(T elem)
		local5 += 1

		INSN_184EBB704:

		if ( == 0)
            goto INSN_184EBB83D
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_184EBB75D
        endif
		ulong local136 = 0
		System.Int32 1 = 1

		System.Int32 int327 = netBuffer.ReadRangedInteger(local136, 1) //(Int32 min, Int32 max)
		this.AggroConsumer_AggroReason = int327

		INSN_184EBB75D:

		if (boolean20 == False)
            goto INSN_184EBB7BD
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AggroTarget = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EBB7BD:

		if (boolean21 == False)
            goto INSN_184EBB820
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.AggroConsumer_AlertTarget = networkId6

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_184EBB820:

		if (boolean22 == False)
            goto INSN_184EBB83D
        endif
		ulong local149 = 0
		System.Int32 2 = 2

		System.Int32 int328 = netBuffer.ReadRangedInteger(local149, 2) //(Int32 min, Int32 max)
		this.AggroConsumer_DeaggroReason = int328

		INSN_184EBB83D:

		if ( == 0)
            goto INSN_184EBB8F4
        endif

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasNextWaypoint = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		this.AiMove_Shared_HasWaypoint = boolean26

		if (boolean23 == False)
            goto INSN_184EBB8BB
        endif
		ulong local160 = 0

		System.Int32 int329 = netBuffer.ReadRangedInteger(local160, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint = int329
		ulong local163 = 0

		System.Int32 int3210 = netBuffer.ReadRangedInteger(local163, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_NextWaypoint.y = int3210

		INSN_184EBB8BB:

		if (boolean24 == False)
            goto INSN_184EBB8F4
        endif
		ulong local166 = 0

		System.Int32 int3211 = netBuffer.ReadRangedInteger(local166, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint = int3211
		ulong local169 = 0

		System.Int32 int3212 = netBuffer.ReadRangedInteger(local169, 0x3200) //(Int32 min, Int32 max)
		this.AiMove_Shared_Waypoint.y = int3212

		INSN_184EBB8F4:

		if ( == 0)
            goto INSN_184EBBAE1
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
            goto INSN_184EBB99C
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier5

		INSN_184EBB99C:

		if (boolean24 == False)
            goto INSN_184EBB9D1
        endif

		System.Single single9 = netBuffer.ReadFloat()
		single8 = single9

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single9) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier6

		INSN_184EBB9D1:

		if (boolean21 == False)
            goto INSN_184EBBA06
        endif

		System.Single single10 = netBuffer.ReadFloat()
		single8 = single10

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single10) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier7

		INSN_184EBBA06:

		if (boolean22 == False)
            goto INSN_184EBBA3B
        endif

		System.Single single11 = netBuffer.ReadFloat()
		single8 = single11

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier8

		INSN_184EBBA3B:

		if ( == 0)
            goto INSN_184EBBA71
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single8 = single12

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier9

		INSN_184EBBA71:

		if ( == 0)
            goto INSN_184EBBAA7
        endif

		System.Single single13 = netBuffer.ReadFloat()
		single8 = single13

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single13) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier10

		INSN_184EBBAA7:

		if ( == 0)
            goto INSN_184EBBAC0
        endif

		System.Single single14 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single14

		INSN_184EBBAC0:

		if ( == 0)
            goto INSN_184EBBAE1
        endif

		System.Boolean boolean35 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean35) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool2

		INSN_184EBBAE1:

		if ( == 0)
            goto INSN_184EBBB24
        endif

		System.Boolean boolean36 = netBuffer.ReadBoolean()

		if (boolean36 == False)
            goto INSN_184EBBB24
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3213.
		this.FactionReference_FactionGuid._Identifier = int3213

		INSN_184EBBB24:

		if ( == 0)
            goto INSN_184EBBC5B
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
            goto INSN_184EBBBA9
        endif

		System.Single single15 = netBuffer.ReadFloat()
		single8 = single15

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single15) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.Health_MaxHealth._Identifier = _Identifier11

		INSN_184EBBBA9:

		if (boolean24 == False)
            goto INSN_184EBBBFA
        endif
		ulong local244 = 0

		System.Single single16 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local244, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_MaxRecoveryHealth = single16

		INSN_184EBBBFA:

		if (boolean21 == False)
            goto INSN_184EBBC12
        endif

		System.Double double2 = netBuffer.ReadDouble()

		INSN_184EBBC12:

		if (boolean22 == False)
            goto INSN_184EBBC5B
        endif
		ulong local249 = 0

		System.Single single17 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local249, 100000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Health_Value = single17

		INSN_184EBBC5B:

		if ( == 0)
            goto INSN_184EBBC92
        endif

		System.Boolean boolean42 = netBuffer.ReadBoolean()

		if (boolean42 == False)
            goto INSN_184EBBC92
        endif

		System.Boolean boolean43 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean43) //(Boolean value)
		this.Height_DisableCorrection = modifiableBool3

		INSN_184EBBC92:

		if ( == 0)
            goto INSN_184EBBCB7
        endif

		System.Boolean boolean44 = netBuffer.ReadBoolean()

		if (boolean44 == False)
            goto INSN_184EBBCB7
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.HybridModelSeed_Seed = byte

		INSN_184EBBCB7:

		if ( == 0)
            goto INSN_184EBBCE6
        endif

		System.Boolean boolean45 = netBuffer.ReadBoolean()

		if (boolean45 == False)
            goto INSN_184EBBCE6
        endif

		System.Boolean boolean46 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean46) //(Boolean value)
		this.IsSpellControlled_Value = modifiableBool4

		INSN_184EBBCE6:

		if ( == 0)
            goto INSN_184EBBD45
        endif

		System.Boolean boolean47 = netBuffer.ReadBoolean()
		boolean23 = boolean47

		System.Boolean boolean48 = netBuffer.ReadBoolean()
		boolean24 = boolean48

		if (boolean23 == False)
            goto INSN_184EBBD25
        endif

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool5 = ProjectM.ModifiableBool.ForceSet(boolean49) //(Boolean value)
		this.MapCollision_FlyOnly = modifiableBool5

		INSN_184EBBD25:

		if (boolean24 == False)
            goto INSN_184EBBD45
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool6 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.MapCollision_IsActive = modifiableBool6

		INSN_184EBBD45:

		if ( == 0)
            goto INSN_184EBBDB9
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean23 = boolean51

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean24 = boolean52

		if (boolean23 == False)
            goto INSN_184EBBD84
        endif

		System.Boolean boolean53 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool7 = ProjectM.ModifiableBool.ForceSet(boolean53) //(Boolean value)
		this.Movement_CanMove = modifiableBool7

		INSN_184EBBD84:

		if (boolean24 == False)
            goto INSN_184EBBDB9
        endif

		System.Single single18 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.Movement_Speed._Identifier = _Identifier12

		INSN_184EBBDB9:

		if ( == 0)
            goto INSN_184EBBF77
        endif

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean23 = boolean54

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean24 = boolean55

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean21 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean22 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184EBBE2A
        endif

		System.Double double3 = netBuffer.ReadDouble()

		INSN_184EBBE2A:

		if (boolean24 == False)
            goto INSN_184EBBE7F
        endif
		System.Int32 12 = 12

		Unity.Mathematics.float2 float2 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, True) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.NetworkInterpolated_Shared_Movement = double3
		this.NetworkInterpolated_Shared_Movement.y = single18

		INSN_184EBBE7F:

		if (boolean21 == False)
            goto INSN_184EBBECD
        endif
		ulong local308 = 0

		System.Single single19 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local308, 15, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.NetworkInterpolated_Shared_ServerMoveVelocity = single19

		INSN_184EBBECD:

		if (boolean22 == False)
            goto INSN_184EBBEF8
        endif

		System.Single single20 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition = single20

		System.Single single21 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerPosition.y = single21

		INSN_184EBBEF8:

		if ( == 0)
            goto INSN_184EBBF3A
        endif
		System.Int32 12 = 12

		Unity.Mathematics.quaternion quaternion = ProjectM.Network.NetworkSync.ReadQuaternion2D()
		this.NetworkInterpolated_Shared_ServerRotation = constant198

		INSN_184EBBF3A:

		if ( == 0)
            goto INSN_184EBBF66
        endif

		System.Single single22 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity = single22

		System.Single single23 = netBuffer.ReadFloat()
		this.NetworkInterpolated_Shared_ServerVelocity.y = single23

		INSN_184EBBF66:

		System.Boolean boolean60 = netBuffer.ReadBoolean()
		this.NetworkInterpolated_Shared_Simulate = boolean60

		INSN_184EBBF77:

		if ( == 0)
            goto INSN_184EBC01C
        endif

		System.Boolean boolean61 = netBuffer.ReadBoolean()
		boolean23 = boolean61

		System.Boolean boolean62 = netBuffer.ReadBoolean()
		boolean24 = boolean62

		System.Boolean boolean63 = netBuffer.ReadBoolean()
		boolean21 = boolean63

		if (boolean23 == False)
            goto INSN_184EBBFC8
        endif

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool8 = ProjectM.ModifiableBool.ForceSet(boolean64) //(Boolean value)
		this.Stealthable_IsStealthed = modifiableBool8

		INSN_184EBBFC8:

		if (boolean24 == False)
            goto INSN_184EBBFE8
        endif

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool9 = ProjectM.ModifiableBool.ForceSet(boolean65) //(Boolean value)
		this.Stealthable_ModelInvisible = modifiableBool9

		INSN_184EBBFE8:

		if (boolean21 == False)
            goto INSN_184EBC01C
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]
		  = int3214.
		this.Stealthable_StealthBushId._Identifier = int3214

		INSN_184EBC01C:

		if ( == 0)
            goto INSN_184EBC1CC
        endif

		System.Boolean boolean66 = netBuffer.ReadBoolean()
		boolean23 = boolean66

		System.Boolean boolean67 = netBuffer.ReadBoolean()
		boolean24 = boolean67

		System.Boolean boolean68 = netBuffer.ReadBoolean()
		boolean21 = boolean68

		System.Boolean boolean69 = netBuffer.ReadBoolean()
		boolean22 = boolean69

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		System.Boolean boolean71 = netBuffer.ReadBoolean()

		if (boolean23 == False)
            goto INSN_184EBC0CA
        endif
		ulong local353 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float22 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local353) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_AimDirection = single23
		this.TargetDirection_AimDirection.z = local308

		INSN_184EBC0CA:

		if (boolean24 == False)
            goto INSN_184EBC0EA
        endif

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool10 = ProjectM.ModifiableBool.ForceSet(boolean72) //(Boolean value)
		this.TargetDirection_CanRotate = modifiableBool10

		INSN_184EBC0EA:

		if (boolean21 == False)
            goto INSN_184EBC135
        endif
		ulong local359 = 0
		ulong local360 = 0

		System.Single single24 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local360, 5000, local359) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.TargetDirection_DefaultRotationSpeed = single24

		INSN_184EBC135:

		if (boolean22 == False)
            goto INSN_184EBC18A
        endif
		ulong local364 = 0
		System.Int32 12 = 12

		Unity.Mathematics.float2 float23 = ProjectM.Network.NetworkSync.ReadDirection2D(netBuffer, 12, local364) //(NetBufferIn& netBuffer, Int32 numOfBits, Boolean canBeZero)
		this.TargetDirection_Direction = single24
		this.TargetDirection_Direction.z = local360

		INSN_184EBC18A:

		if ( == 0)
            goto INSN_184EBC1AB
        endif

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool11 = ProjectM.ModifiableBool.ForceSet(boolean73) //(Boolean value)
		this.TargetDirection_ForceRotateTowardsMovement = modifiableBool11

		INSN_184EBC1AB:

		if ( == 0)
            goto INSN_184EBC1CC
        endif

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool12 = ProjectM.ModifiableBool.ForceSet(boolean74) //(Boolean value)
		this.TargetDirection_RotateTowardsMouse = modifiableBool12

		INSN_184EBC1CC:

		if ( == 0)
            goto INSN_184EBC24E
        endif

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		if (boolean75 == False)
            goto INSN_184EBC24E
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Team_Value = networkId7

		System.Char char = System.Convert.ToChar({'701' (constant value of type System.UInt16)}) //(UInt16 value)

		.AddOrUpdateComponentWeakRef()

		INSN_184EBC24E:

		if ( == 0)
            goto INSN_184EBC284
        endif

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		if (boolean76 == False)
            goto INSN_184EBC284
        endif
		ulong local385 = 0

		System.Int32 int3215 = netBuffer.ReadRangedInteger(local385, 255) //(Int32 min, Int32 max)
		this.TileModel_DisabledTileTypes = int3215

		INSN_184EBC284:

		if ( == 0)
            goto INSN_184EBC2B2
        endif

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		if (boolean77 == False)
            goto INSN_184EBC2B2
        endif
		ulong local390 = 0

		System.Int32 int3216 = netBuffer.ReadRangedInteger(local390, 200) //(Int32 min, Int32 max)
		this.UnitLevel_Level = int3216

		INSN_184EBC2B2:

		if ( == 0)
            goto INSN_184EBC326
        endif

		System.Boolean boolean78 = netBuffer.ReadBoolean()

		System.Boolean boolean79 = netBuffer.ReadBoolean()

		if (boolean78 == False)
            goto INSN_184EBC2F1
        endif

		System.Boolean boolean80 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool13 = ProjectM.ModifiableBool.ForceSet(boolean80) //(Boolean value)
		this.Vision_FlyingHeightVision = modifiableBool13

		INSN_184EBC2F1:

		if (boolean79 == False)
            goto INSN_184EBC326
        endif

		System.Single single25 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single25) //(Single value)

		INSN_184EBC326:
		return


