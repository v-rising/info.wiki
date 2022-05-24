Type: Snapshot_ikdbdfbhk


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ikdbdfbhk
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>& buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_FollowerBuffer>& buffer_FollowerBuffer)
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local9 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local7 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local6, local11, 34) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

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
		System.Int32 33 = 33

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
		ulong local47 = 0

		if (item != 0)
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
		    System.Int32 43 = 43

		    [instruction error - managed method being called is null]
		    System.Int32 44 = 44

		    [instruction error - managed method being called is null]
		    System.Int32 45 = 45

		    [instruction error - managed method being called is null]
		    System.Int32 46 = 46

		    [instruction error - managed method being called is null]
		    System.Int32 47 = 47

		    [instruction error - managed method being called is null]
		    System.Int32 48 = 48

		    [instruction error - managed method being called is null]
		    System.Int32 49 = 49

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
                goto INSN_1820C3E08
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastAbility = this.AbilityBar_Shared_CastAbility

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastAbility) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean = .TryAdd()

		    INSN_1820C3E08:

		    if (item == 0)
                goto INSN_1820C3E54
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_CastGroup = this.AbilityBar_Shared_CastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_CastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean2 = .TryAdd()

		    INSN_1820C3E54:

		    if (item == 0)
                goto INSN_1820C3E69
            endif

		    netBuffer.Write()

		    INSN_1820C3E69:

		    if ( == 0)
                goto INSN_1820C40A8
            endif
		    System.Single abilityBar_Shared_CastTime = this.AbilityBar_Shared_CastTime

		    if (local47 > abilityBar_Shared_CastTime)
                goto INSN_1820C3E90
            endif

		    if (abilityBar_Shared_CastTime <= 10)
                goto INSN_1820C4038
            endif

		    INSN_1820C3E90:
		    System.Object[] local91 = new System.Object[4]

		    if (local91 == 0)
                goto INSN_1820C3EE4
            endif

		    if (local91 == 0)
                goto INSN_1820C818E
            endif

		    INSN_1820C3EE4:
		    local91[0] = local91
		    System.Single abilityBar_Shared_CastTime2 = this.AbilityBar_Shared_CastTime

		    if (local91 == 0)
                goto INSN_1820C3F39
            endif

		    if (local91 == 0)
                goto INSN_1820C81AE
            endif

		    INSN_1820C3F39:
		    local91[1] = local91

		    if (local95 == 0)
                goto INSN_1820C3F8B
            endif

		    if (local95 == 0)
                goto INSN_1820C81CE
            endif

		    INSN_1820C3F8B:
		    local91[2] = local95

		    if (local95 == 0)
                goto INSN_1820C3FDD
            endif

		    if (local95 == 0)
                goto INSN_1820C81EE
            endif

		    INSN_1820C3FDD:
		    local91[3] = local95

		    System.String string = System.String.Format("Synced Float '(float)AbilityBar_Shared_CastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local91) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Single abilityBar_Shared_CastTime3 = this.AbilityBar_Shared_CastTime

		    INSN_1820C4038:
		    abilityBar_Shared_CastTime2 = abilityBar_Shared_CastTime3

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1820C404C
            endif

		    if (abilityBar_Shared_CastTime3 <= 10)
                goto INSN_1820C4050
            endif

		    INSN_1820C404C:

		    INSN_1820C4050:

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_1820C4063
            endif

		    if (local47 <= 10)
                goto INSN_1820C4066
            endif

		    INSN_1820C4063:
		    ulong local103 = 0

		    INSN_1820C4066:
		    ulong local104 = 0
		    ulong local105 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local103, local105, 10, local106) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820C40A8:
		    ulong local107 = 0

		    if ( == 0)
                goto INSN_1820C40C2
            endif
		    System.Single _Value = this.AbilityBar_Shared_CooldownModifier._Value

		    netBuffer.Write(_Value) //(Single source)

		    INSN_1820C40C2:

		    if ( == 0)
                goto INSN_1820C42F4
            endif
		    System.Single abilityBar_Shared_GlobalCooldown = this.AbilityBar_Shared_GlobalCooldown

		    if (local47 > abilityBar_Shared_GlobalCooldown)
                goto INSN_1820C40E1
            endif

		    if (abilityBar_Shared_GlobalCooldown <= 10)
                goto INSN_1820C4289
            endif

		    INSN_1820C40E1:
		    System.Object[] local111 = new System.Object[4]

		    if (local111 == 0)
                goto INSN_1820C4135
            endif

		    if (local111 == 0)
                goto INSN_1820C8214
            endif

		    INSN_1820C4135:
		    local111[0] = local111
		    System.Single abilityBar_Shared_GlobalCooldown2 = this.AbilityBar_Shared_GlobalCooldown

		    if (local111 == 0)
                goto INSN_1820C418A
            endif

		    if (local111 == 0)
                goto INSN_1820C8234
            endif

		    INSN_1820C418A:
		    local111[1] = local111

		    if (local115 == 0)
                goto INSN_1820C41DC
            endif

		    if (local115 == 0)
                goto INSN_1820C8254
            endif

		    INSN_1820C41DC:
		    local111[2] = local115

		    if (local115 == 0)
                goto INSN_1820C422E
            endif

		    if (local115 == 0)
                goto INSN_1820C8274
            endif

		    INSN_1820C422E:
		    local111[3] = local115

		    System.String string2 = System.String.Format("Synced Float '(float)AbilityBar_Shared_GlobalCooldown' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local111) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    System.Single abilityBar_Shared_GlobalCooldown3 = this.AbilityBar_Shared_GlobalCooldown

		    INSN_1820C4289:
		    abilityBar_Shared_GlobalCooldown2 = abilityBar_Shared_GlobalCooldown3

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1820C429D
            endif

		    if (abilityBar_Shared_GlobalCooldown3 <= 10)
                goto INSN_1820C42A1
            endif

		    INSN_1820C429D:

		    INSN_1820C42A1:

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1820C42B4
            endif

		    if (local47 <= 10)
                goto INSN_1820C42B7
            endif

		    INSN_1820C42B4:
		    ulong local123 = 0

		    INSN_1820C42B7:
		    ulong local124 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local123, local124, 10, local125) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820C42F4:

		    if ( == 0)
                goto INSN_1820C4309
            endif

		    netBuffer.Write()

		    INSN_1820C4309:

		    if ( == 0)
                goto INSN_1820C431E
            endif
		    System.Int32 _Value2 = this.AbilityBar_Shared_LimitAbilityPriority._Value

		    netBuffer.Write(_Value2) //(Int32 source)

		    INSN_1820C431E:

		    if ( == 0)
                goto INSN_1820C4550
            endif
		    System.Single abilityBar_Shared_PostCastTime = this.AbilityBar_Shared_PostCastTime

		    if (local47 > abilityBar_Shared_PostCastTime)
                goto INSN_1820C433D
            endif

		    if (abilityBar_Shared_PostCastTime <= 10)
                goto INSN_1820C44E5
            endif

		    INSN_1820C433D:
		    System.Object[] local131 = new System.Object[4]

		    if (local131 == 0)
                goto INSN_1820C4391
            endif

		    if (local131 == 0)
                goto INSN_1820C8294
            endif

		    INSN_1820C4391:
		    local131[0] = local131
		    System.Single abilityBar_Shared_PostCastTime2 = this.AbilityBar_Shared_PostCastTime

		    if (local131 == 0)
                goto INSN_1820C43E6
            endif

		    if (local131 == 0)
                goto INSN_1820C82BA
            endif

		    INSN_1820C43E6:
		    local131[1] = local131

		    if (local135 == 0)
                goto INSN_1820C4438
            endif

		    if (local135 == 0)
                goto INSN_1820C82DA
            endif

		    INSN_1820C4438:
		    local131[2] = local135

		    if (local135 == 0)
                goto INSN_1820C448A
            endif

		    if (local135 == 0)
                goto INSN_1820C82FA
            endif

		    INSN_1820C448A:
		    local131[3] = local135

		    System.String string3 = System.String.Format("Synced Float '(float)AbilityBar_Shared_PostCastTime' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local131) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		    System.Single abilityBar_Shared_PostCastTime3 = this.AbilityBar_Shared_PostCastTime

		    INSN_1820C44E5:
		    abilityBar_Shared_PostCastTime2 = abilityBar_Shared_PostCastTime3

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1820C44F9
            endif

		    if (abilityBar_Shared_PostCastTime3 <= 10)
                goto INSN_1820C44FD
            endif

		    INSN_1820C44F9:

		    INSN_1820C44FD:

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1820C4510
            endif

		    if (local47 <= 10)
                goto INSN_1820C4513
            endif

		    INSN_1820C4510:
		    ulong local143 = 0

		    INSN_1820C4513:
		    ulong local144 = 0

		    ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, local143, local144, 10, local145) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		    INSN_1820C4550:

		    if ( == 0)
                goto INSN_1820C459E
            endif
		    ProjectM.Network.NetworkId abilityBar_Shared_PreviousCastGroup = this.AbilityBar_Shared_PreviousCastGroup

		    ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, abilityBar_Shared_PreviousCastGroup) //(NetBufferOut& netBuffer, NetworkId networkId)

		    System.Boolean boolean3 = .TryAdd()

		    INSN_1820C459E:

		    if ( == 0)
                goto INSN_1820C45B3
            endif
		    System.Int32 abilityBar_Shared_ServerCastCounter = this.AbilityBar_Shared_ServerCastCounter

		    netBuffer.Write(abilityBar_Shared_ServerCastCounter) //(Int32 source)

		    INSN_1820C45B3:

		    if ( == 0)
                goto INSN_1820C45C8
            endif
		    System.Int32 abilityBar_Shared_ServerInterruptCounter = this.AbilityBar_Shared_ServerInterruptCounter

		    netBuffer.Write(abilityBar_Shared_ServerInterruptCounter) //(Int32 source)

		    INSN_1820C45C8:

		    if ( == 0)
                goto INSN_1820C45DF
            endif
		    System.Single _Value3 = this.AbilityBar_Shared_SpellCooldownModifier._Value

		    netBuffer.Write(_Value3) //(Single source)

		    INSN_1820C45DF:

		    if ( == 0)
                goto INSN_1820C45F6
            endif
		    System.Single _Value4 = this.AbilityBar_Shared_TravelCooldownModifier._Value

		    netBuffer.Write(_Value4) //(Single source)

		    INSN_1820C45F6:

		    if ( == 0)
                goto INSN_1820C460D
            endif
		    System.Single _Value5 = this.AbilityBar_Shared_WeaponCooldownModifier._Value

		    netBuffer.Write(_Value5) //(Single source)

		    INSN_1820C460D:
		endif
        

		if ( == 0)
            goto INSN_1820C4718
        endif

		System.Int32 length = .Length

		netBuffer.Write(length) //(Int32 source)

		System.Int32 length2 = netBuffer.Length

		if (length2 <= 0)
            goto INSN_1820C4718
        endif

		T item2 = netBuffer.Item
		  = .

		ProjectM.Network.NetworkSync.WriteNetworkId()

		System.Boolean boolean4 = .TryAdd()

		netBuffer.Write()
		local7 += 1

		System.Int32 length3 = netBuffer.Length

		INSN_1820C4718:

		if (item == 0)
            goto INSN_1820C4C84
        endif
		System.Int32 50 = 50

		[instruction error - managed method being called is null]
		System.Int32 51 = 51

		[instruction error - managed method being called is null]
		System.Int32 52 = 52

		[instruction error - managed method being called is null]
		System.Int32 53 = 53

		[instruction error - managed method being called is null]
		System.Int32 54 = 54

		[instruction error - managed method being called is null]

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		netBuffer.Write(length3) //(Boolean value)

		if (length3 == 0)
            goto INSN_1820C47E4
        endif

		netBuffer.Write()

		INSN_1820C47E4:

		if (length3 == 0)
            goto INSN_1820C47FC
        endif
		System.Single _Value6 = this.Blood_MaxBlood._Value

		netBuffer.Write(_Value6) //(Single source)

		INSN_1820C47FC:

		if (length3 == 0)
            goto INSN_1820C4A26
        endif
		System.Single blood_Quality = this.Blood_Quality

		if (local47 > blood_Quality)
            goto INSN_1820C4823
        endif

		if (blood_Quality <= 100)
            goto INSN_1820C49D3
        endif

		INSN_1820C4823:
		System.Object[] local183 = new System.Object[4]
		ProjectM.PrefabGUID prefabGUID = data.PrefabGUID

		if (local183 == 0)
            goto INSN_1820C4879
        endif

		if (local183 == 0)
            goto INSN_1820C831A
        endif

		INSN_1820C4879:
		local183[0] = local183
		System.Single blood_Quality2 = this.Blood_Quality

		if (local183 == 0)
            goto INSN_1820C48D1
        endif

		if (local183 == 0)
            goto INSN_1820C8340
        endif

		INSN_1820C48D1:
		local183[1] = local183

		if (local187 == 0)
            goto INSN_1820C4923
        endif

		if (local187 == 0)
            goto INSN_1820C8360
        endif

		INSN_1820C4923:
		local183[2] = local187

		if (local187 == 0)
            goto INSN_1820C4975
        endif

		if (local187 == 0)
            goto INSN_1820C8380
        endif

		INSN_1820C4975:
		local183[3] = local187

		System.String string4 = System.String.Format("Synced Float '(float)Blood_Quality' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local183) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string4) //(Object message)
		System.Single blood_Quality3 = this.Blood_Quality

		INSN_1820C49D3:

		System.Single single = Unity.Mathematics.math.clamp(blood_Quality3, local47, 100) //(Single x, Single a, Single b)

		INSN_1820C4A26:

		if (length3 == 0)
            goto INSN_1820C4A3D
        endif
		System.Boolean _Value7 = this.Blood_ShowBloodHUD._Value

		netBuffer.Write(_Value7) //(Boolean value)

		INSN_1820C4A3D:

		if ( == 0)
            goto INSN_1820C4C84
        endif
		System.Single blood_Value = this.Blood_Value

		if (blood_Value <= 1000)
            goto INSN_1820C4C1D
        endif
		System.Object[] local198 = new System.Object[4]

		if (local198 == 0)
            goto INSN_1820C4AC3
        endif

		if (local198 == 0)
            goto INSN_1820C83A0
        endif

		INSN_1820C4AC3:
		local198[0] = local198
		System.Single blood_Value2 = this.Blood_Value

		if (local198 == 0)
            goto INSN_1820C4B1B
        endif

		if (local198 == 0)
            goto INSN_1820C83C6
        endif

		INSN_1820C4B1B:
		local198[1] = local198

		if (local198 == 0)
            goto INSN_1820C4B6D
        endif

		if (local198 == 0)
            goto INSN_1820C83E6
        endif

		INSN_1820C4B6D:
		local198[2] = local198

		if (local198 == 0)
            goto INSN_1820C4BBF
        endif

		if (local198 == 0)
            goto INSN_1820C8406
        endif

		INSN_1820C4BBF:
		local198[3] = local198

		System.String string5 = System.String.Format("Synced Float '(float)Blood_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local198) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Single blood_Value3 = this.Blood_Value

		INSN_1820C4C1D:

		System.Single single2 = Unity.Mathematics.math.clamp(blood_Value3, -100, 1000) //(Single x, Single a, Single b)

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, single2, -100, 1000, local210) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1820C4C84:

		if ( == 0)
            goto INSN_1820C4D3F
        endif
		System.Int32 55 = 55

		[instruction error - managed method being called is null]
		System.Int32 56 = 56

		[instruction error - managed method being called is null]
		System.Int32 57 = 57

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_1820C4D10
        endif
		System.Single _Value8 = this.CanFly_FlyingHeight._Value

		netBuffer.Write(_Value8) //(Single source)

		INSN_1820C4D10:

		if (string5 == 0)
            goto INSN_1820C4D28
        endif
		System.Single _Value9 = this.CanFly_HeightAboveObstacle._Value

		netBuffer.Write(_Value9) //(Single source)

		INSN_1820C4D28:

		if (string5 == 0)
            goto INSN_1820C4D3F
        endif
		System.Boolean _Value10 = this.CanFly_IsFlying._Value

		netBuffer.Write(_Value10) //(Boolean value)

		INSN_1820C4D3F:

		if ( == 0)
            goto INSN_1820C4D8F
        endif
		System.Int32 59 = 59

		[instruction error - managed method being called is null]

		netBuffer.Write()
		System.Boolean characterVoiceActivity_IsSpeaking = this.CharacterVoiceActivity_IsSpeaking

		netBuffer.Write(characterVoiceActivity_IsSpeaking) //(Boolean value)

		if (string5 == 0)
            goto INSN_1820C4D8F
        endif
		System.Int32 characterVoiceActivity_VOIPUsername = this.CharacterVoiceActivity_VOIPUsername

		netBuffer.Write(characterVoiceActivity_VOIPUsername) //(Int32 source)

		INSN_1820C4D8F:

		if ( == 0)
            goto INSN_1820C4DDF
        endif
		System.Int32 61 = 61

		[instruction error - managed method being called is null]

		netBuffer.Write()
		System.Boolean combatMusicListener_Shared_PlayOutro = this.CombatMusicListener_Shared_PlayOutro

		netBuffer.Write(combatMusicListener_Shared_PlayOutro) //(Boolean value)

		if (string5 == 0)
            goto INSN_1820C4DDF
        endif

		netBuffer.Write()

		INSN_1820C4DDF:

		if ( == 0)
            goto INSN_1820C4FC8
        endif
		System.Int32 62 = 62

		[instruction error - managed method being called is null]
		System.Int32 63 = 63

		[instruction error - managed method being called is null]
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

		netBuffer.Write()

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_1820C4F20
        endif
		System.Byte customizationFeatures_AccessoriesIndex = this.CustomizationFeatures_AccessoriesIndex

		netBuffer.Write(customizationFeatures_AccessoriesIndex) //(Byte source)

		INSN_1820C4F20:

		if (string5 == 0)
            goto INSN_1820C4F37
        endif
		System.Byte customizationFeatures_EyeColorIndex = this.CustomizationFeatures_EyeColorIndex

		netBuffer.Write(customizationFeatures_EyeColorIndex) //(Byte source)

		INSN_1820C4F37:

		if (string5 == 0)
            goto INSN_1820C4F4E
        endif
		System.Byte customizationFeatures_FaceIndex = this.CustomizationFeatures_FaceIndex

		netBuffer.Write(customizationFeatures_FaceIndex) //(Byte source)

		INSN_1820C4F4E:

		if (string5 == 0)
            goto INSN_1820C4F65
        endif
		System.Byte customizationFeatures_FeaturesIndex = this.CustomizationFeatures_FeaturesIndex

		netBuffer.Write(customizationFeatures_FeaturesIndex) //(Byte source)

		INSN_1820C4F65:

		if ( == 0)
            goto INSN_1820C4F7D
        endif
		System.Byte customizationFeatures_GenderIndex = this.CustomizationFeatures_GenderIndex

		netBuffer.Write(customizationFeatures_GenderIndex) //(Byte source)

		INSN_1820C4F7D:

		if ( == 0)
            goto INSN_1820C4F96
        endif
		System.Byte customizationFeatures_HairColorIndex = this.CustomizationFeatures_HairColorIndex

		netBuffer.Write(customizationFeatures_HairColorIndex) //(Byte source)

		INSN_1820C4F96:

		if ( == 0)
            goto INSN_1820C4FAF
        endif
		System.Byte customizationFeatures_HairStyleIndex = this.CustomizationFeatures_HairStyleIndex

		netBuffer.Write(customizationFeatures_HairStyleIndex) //(Byte source)

		INSN_1820C4FAF:

		if ( == 0)
            goto INSN_1820C4FC8
        endif
		System.Byte customizationFeatures_SkintoneIndex = this.CustomizationFeatures_SkintoneIndex

		netBuffer.Write(customizationFeatures_SkintoneIndex) //(Byte source)

		INSN_1820C4FC8:

		if ( == 0)
            goto INSN_1820C502E
        endif
		System.Int32 70 = 70

		[instruction error - managed method being called is null]

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_1820C502E
        endif

		netBuffer.Write()
		System.Single single3 = this.DeathRagdollForce_Force.y

		netBuffer.Write(single3) //(Single source)
		System.Single single4 = this.DeathRagdollForce_Force.z

		netBuffer.Write(single4) //(Single source)

		INSN_1820C502E:

		if ( == 0)
            goto INSN_1820C521E
        endif
		System.Int32 71 = 71

		[instruction error - managed method being called is null]
		System.Int32 72 = 72

		[instruction error - managed method being called is null]
		System.Int32 73 = 73

		[instruction error - managed method being called is null]
		System.Int32 74 = 74

		[instruction error - managed method being called is null]
		System.Int32 75 = 75

		[instruction error - managed method being called is null]
		System.Int32 76 = 76

		[instruction error - managed method being called is null]
		System.Int32 77 = 77

		[instruction error - managed method being called is null]
		System.Int32 78 = 78

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_1820C5170
        endif
		System.Single _Value11 = this.DynamicCollision_AgainstPlayers_HardnessThreshold._Value

		netBuffer.Write(_Value11) //(Single source)

		INSN_1820C5170:

		if (string5 == 0)
            goto INSN_1820C5188
        endif
		System.Single _Value12 = this.DynamicCollision_AgainstPlayers_PushStrengthMax._Value

		netBuffer.Write(_Value12) //(Single source)

		INSN_1820C5188:

		if (string5 == 0)
            goto INSN_1820C51A0
        endif
		System.Single _Value13 = this.DynamicCollision_AgainstPlayers_PushStrengthMin._Value

		netBuffer.Write(_Value13) //(Single source)

		INSN_1820C51A0:

		if (string5 == 0)
            goto INSN_1820C51B8
        endif
		System.Single _Value14 = this.DynamicCollision_AgainstUnits_HardnessThreshold._Value

		netBuffer.Write(_Value14) //(Single source)

		INSN_1820C51B8:

		if ( == 0)
            goto INSN_1820C51D1
        endif
		System.Single _Value15 = this.DynamicCollision_AgainstUnits_PushStrengthMax._Value

		netBuffer.Write(_Value15) //(Single source)

		INSN_1820C51D1:

		if ( == 0)
            goto INSN_1820C51EB
        endif
		System.Single _Value16 = this.DynamicCollision_AgainstUnits_PushStrengthMin._Value

		netBuffer.Write(_Value16) //(Single source)

		INSN_1820C51EB:

		if ( == 0)
            goto INSN_1820C5205
        endif
		System.Single dynamicCollision_AgainstUnits_RadiusVariation = this.DynamicCollision_AgainstUnits_RadiusVariation

		netBuffer.Write(dynamicCollision_AgainstUnits_RadiusVariation) //(Single source)

		INSN_1820C5205:

		if ( == 0)
            goto INSN_1820C521E
        endif
		System.Boolean _Value17 = this.DynamicCollision_IsActive._Value

		netBuffer.Write(_Value17) //(Boolean value)

		INSN_1820C521E:

		if ( == 0)
            goto INSN_1820C5526
        endif
		System.Int32 79 = 79

		[instruction error - managed method being called is null]
		System.Int32 80 = 80

		[instruction error - managed method being called is null]
		System.Int32 81 = 81

		[instruction error - managed method being called is null]
		System.Int32 82 = 82

		[instruction error - managed method being called is null]

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string5 == 0)
            goto INSN_1820C52CE
        endif
		System.Single _Value18 = this.Energy_GainPerSecond._Value

		netBuffer.Write(_Value18) //(Single source)

		INSN_1820C52CE:

		if (string5 == 0)
            goto INSN_1820C52E6
        endif
		System.Single _Value19 = this.Energy_MaxEnergy._Value

		netBuffer.Write(_Value19) //(Single source)

		INSN_1820C52E6:

		if (string5 == 0)
            goto INSN_1820C52FE
        endif
		System.Single _Value20 = this.Energy_RegainEnergyChance._Value

		netBuffer.Write(_Value20) //(Single source)

		INSN_1820C52FE:

		if (string5 == 0)
            goto INSN_1820C5526
        endif
		System.Single energy_Value = this.Energy_Value

		if (local47 > energy_Value)
            goto INSN_1820C5325
        endif

		if (energy_Value <= 200)
            goto INSN_1820C54D3
        endif

		INSN_1820C5325:
		System.Object[] local322 = new System.Object[4]

		if (local322 == 0)
            goto INSN_1820C5379
        endif

		if (local322 == 0)
            goto INSN_1820C8426
        endif

		INSN_1820C5379:
		local322[0] = local322
		System.Single energy_Value2 = this.Energy_Value

		if (local322 == 0)
            goto INSN_1820C53D1
        endif

		if (local322 == 0)
            goto INSN_1820C844C
        endif

		INSN_1820C53D1:
		local322[1] = local322

		if (local326 == 0)
            goto INSN_1820C5423
        endif

		if (local326 == 0)
            goto INSN_1820C846C
        endif

		INSN_1820C5423:
		local322[2] = local326

		if (local326 == 0)
            goto INSN_1820C5475
        endif

		if (local326 == 0)
            goto INSN_1820C848C
        endif

		INSN_1820C5475:
		local322[3] = local326

		System.String string6 = System.String.Format("Synced Float '(float)Energy_Value' out of range. PrefabGuid: {0} Value: {1}, Min: {2}, Max: {3}", local322) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string6) //(Object message)
		System.Single energy_Value3 = this.Energy_Value

		INSN_1820C54D3:

		System.Single single5 = Unity.Mathematics.math.clamp(energy_Value3, local47, 200) //(Single x, Single a, Single b)

		ProjectM.Network.NetworkSync.WriteRangedFloat(netBuffer, single5, local47, 200, local335) //(NetBufferOut& netBuffer, Single value, Single min, Single max, Int32 decimals)

		INSN_1820C5526:

		if ( == 0)
            goto INSN_1820C5CFE
        endif
		System.Int32 83 = 83

		[instruction error - managed method being called is null]
		System.Int32 84 = 84

		[instruction error - managed method being called is null]
		System.Int32 85 = 85

		[instruction error - managed method being called is null]
		System.Int32 86 = 86

		[instruction error - managed method being called is null]
		System.Int32 87 = 87

		[instruction error - managed method being called is null]
		System.Int32 88 = 88

		[instruction error - managed method being called is null]
		System.Int32 89 = 89

		[instruction error - managed method being called is null]
		System.Int32 90 = 90

		[instruction error - managed method being called is null]
		System.Int32 91 = 91

		[instruction error - managed method being called is null]
		System.Int32 92 = 92

		[instruction error - managed method being called is null]
		System.Int32 93 = 93

		[instruction error - managed method being called is null]
		System.Int32 94 = 94

		[instruction error - managed method being called is null]
		System.Int32 95 = 95

		[instruction error - managed method being called is null]
		System.Int32 96 = 96

		[instruction error - managed method being called is null]
		System.Int32 97 = 97

		[instruction error - managed method being called is null]
		System.Int32 98 = 98

		[instruction error - managed method being called is null]
		System.Int32 99 = 99

		[instruction error - managed method being called is null]
		System.Int32 100 = 100

		[instruction error - managed method being called is null]
		System.Int32 101 = 101

		[instruction error - managed method being called is null]
		System.Int32 102 = 102

		[instruction error - managed method being called is null]
		System.Int32 103 = 103

		[instruction error - managed method being called is null]
		System.Int32 104 = 104

		[instruction error - managed method being called is null]
		System.Int32 105 = 105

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

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		netBuffer.Write()

		if (string6 == 0)
            goto INSN_1820C58D6
        endif
		ProjectM.Network.NetworkId equipment_ArmorChestSlotEntity = this.Equipment_ArmorChestSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ArmorChestSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean5 = .TryAdd()

		INSN_1820C58D6:

		if (string6 == 0)
            goto INSN_1820C58F0
        endif

		netBuffer.Write()

		INSN_1820C58F0:

		if (string6 == 0)
            goto INSN_1820C5941
        endif
		ProjectM.Network.NetworkId equipment_ArmorFootgearSlotEntity = this.Equipment_ArmorFootgearSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ArmorFootgearSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean6 = .TryAdd()

		INSN_1820C5941:

		if ( == 0)
            goto INSN_1820C5959
        endif

		netBuffer.Write()

		INSN_1820C5959:

		if ( == 0)
            goto INSN_1820C59AB
        endif
		ProjectM.Network.NetworkId equipment_ArmorGlovesSlotEntity = this.Equipment_ArmorGlovesSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ArmorGlovesSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean7 = .TryAdd()

		INSN_1820C59AB:

		if ( == 0)
            goto INSN_1820C59C3
        endif

		netBuffer.Write()

		INSN_1820C59C3:

		if ( == 0)
            goto INSN_1820C5A16
        endif
		ProjectM.Network.NetworkId equipment_ArmorHeadgearSlotEntity = this.Equipment_ArmorHeadgearSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ArmorHeadgearSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean8 = .TryAdd()

		INSN_1820C5A16:

		if ( == 0)
            goto INSN_1820C5A2E
        endif

		netBuffer.Write()

		INSN_1820C5A2E:

		if ( == 0)
            goto INSN_1820C5A81
        endif
		ProjectM.Network.NetworkId equipment_ArmorLegsSlotEntity = this.Equipment_ArmorLegsSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ArmorLegsSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean9 = .TryAdd()

		INSN_1820C5A81:

		if ( == 0)
            goto INSN_1820C5A99
        endif

		netBuffer.Write()

		INSN_1820C5A99:

		if ( == 0)
            goto INSN_1820C5AB3
        endif
		System.Single _Value21 = this.Equipment_ArmorLevel._Value

		netBuffer.Write(_Value21) //(Single source)

		INSN_1820C5AB3:

		if ( == 0)
            goto INSN_1820C5B06
        endif
		ProjectM.Network.NetworkId equipment_CloakSlotEntity = this.Equipment_CloakSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_CloakSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean10 = .TryAdd()

		INSN_1820C5B06:

		if ( == 0)
            goto INSN_1820C5B1E
        endif

		netBuffer.Write()

		INSN_1820C5B1E:

		if ( == 0)
            goto INSN_1820C5B71
        endif
		ProjectM.Network.NetworkId equipment_ClothChestSlotEntity = this.Equipment_ClothChestSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ClothChestSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean11 = .TryAdd()

		INSN_1820C5B71:

		if ( == 0)
            goto INSN_1820C5B89
        endif

		netBuffer.Write()

		INSN_1820C5B89:

		if ( == 0)
            goto INSN_1820C5BDC
        endif
		ProjectM.Network.NetworkId equipment_ClothLegsSlotEntity = this.Equipment_ClothLegsSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_ClothLegsSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean12 = .TryAdd()

		INSN_1820C5BDC:

		if ( == 0)
            goto INSN_1820C5BF4
        endif

		netBuffer.Write()

		INSN_1820C5BF4:

		if ( == 0)
            goto INSN_1820C5C47
        endif
		ProjectM.Network.NetworkId equipment_GrimoireSlotEntity = this.Equipment_GrimoireSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_GrimoireSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean13 = .TryAdd()

		INSN_1820C5C47:

		if ( == 0)
            goto INSN_1820C5C5F
        endif

		netBuffer.Write()

		INSN_1820C5C5F:

		if ( == 0)
            goto INSN_1820C5C79
        endif
		System.Single _Value22 = this.Equipment_SpellLevel._Value

		netBuffer.Write(_Value22) //(Single source)

		INSN_1820C5C79:

		if ( == 0)
            goto INSN_1820C5C93
        endif
		System.Single _Value23 = this.Equipment_WeaponLevel._Value

		netBuffer.Write(_Value23) //(Single source)

		INSN_1820C5C93:

		if ( == 0)
            goto INSN_1820C5CE6
        endif
		ProjectM.Network.NetworkId equipment_WeaponSlotEntity = this.Equipment_WeaponSlotEntity

		ProjectM.Network.NetworkSync.WriteNetworkId(netBuffer, equipment_WeaponSlotEntity) //(NetBufferOut& netBuffer, NetworkId networkId)

		System.Boolean boolean14 = .TryAdd()

		INSN_1820C5CE6:

		if ( == 0)
            goto INSN_1820C5CFE
        endif

		netBuffer.Write()

		INSN_1820C5CFE:

		if ( == 0)
            goto INSN_1820C5D3C
        endif
		System.Int32 106 = 106

		[instruction error - managed method being called is null]

		netBuffer.Write(boolean14) //(Boolean value)

		if (boolean14 == False)
            goto INSN_1820C5D3C
        endif

		netBuffer.Write()

		INSN_1820C5D3C:

		if ( == 0)
            goto INSN_1820C5E25
        endif

		System.Int32 length4 = netBuffer.Length

		netBuffer.Write(length4) //(Int32 source)

		System.Int32 length5 = netBuffer.Length

		if (length5 <= 0)
            goto INSN_1820C5E25
        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_ikdbdfbhk
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer> buffer_AbilityGroupSlotBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_FollowerBuffer> buffer_FollowerBuffer)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 34 = 34
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]

		ProjectM.Network.NetworkSync.ReadBitsUpTo64()

		[instruction error - managed method being called is null]
		System.Int32 32 = 32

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
		System.Int32 33 = 33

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
                goto INSN_1820C0D2A
            endif

		    ProjectM.Network.NetworkId networkId = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastAbility = networkId

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820C0D2A:

		    if (boolean3 == False)
                goto INSN_1820C0D8B
            endif

		    ProjectM.Network.NetworkId networkId2 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_CastGroup = networkId2

		    [instruction error - managed method being called is null]
		    ulong local88 = 0

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820C0D8B:
		    ulong local89 = 0

		    if (boolean4 == False)
                goto INSN_1820C0DA3
            endif

		    System.Double double = netBuffer.ReadDouble()

		    INSN_1820C0DA3:

		    if ( == 0)
                goto INSN_1820C0DEE
            endif
		    ulong local92 = 0

		    System.Single single = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local92, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_CastTime = single

		    INSN_1820C0DEE:

		    if ( == 0)
                goto INSN_1820C0E1E
            endif

		    System.Single single2 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet(single2) //(Single value)
		    System.UInt16 _Identifier = modifiableFloat._Identifier
		    this.AbilityBar_Shared_CooldownModifier._Identifier = _Identifier

		    INSN_1820C0E1E:

		    if ( == 0)
                goto INSN_1820C0E61
            endif
		    ulong local99 = 0

		    System.Single single3 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local99, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_GlobalCooldown = single3

		    INSN_1820C0E61:

		    if ( == 0)
                goto INSN_1820C0E75
            endif

		    System.Int32 int32 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_InterruptTypes = int32

		    INSN_1820C0E75:

		    if ( == 0)
                goto INSN_1820C0EA4
            endif

		    System.Int32 int322 = netBuffer.ReadInt32()

		    [instruction error - managed method being called is null]
		      = int322.
		    this.AbilityBar_Shared_LimitAbilityPriority._Identifier = int322

		    INSN_1820C0EA4:

		    if ( == 0)
                goto INSN_1820C0EE7
            endif
		    ulong local106 = 0

		    System.Single single4 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local106, 10, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		    this.AbilityBar_Shared_PostCastTime = single4

		    INSN_1820C0EE7:

		    if ( == 0)
                goto INSN_1820C0F44
            endif

		    ProjectM.Network.NetworkId networkId3 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		    this.AbilityBar_Shared_PreviousCastGroup = networkId3

		    [instruction error - managed method being called is null]

		    .AddOrUpdateComponentWeakRef()

		    INSN_1820C0F44:

		    if ( == 0)
                goto INSN_1820C0F58
            endif

		    System.Int32 int323 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerCastCounter = int323

		    INSN_1820C0F58:

		    if ( == 0)
                goto INSN_1820C0F6C
            endif

		    System.Int32 int324 = netBuffer.ReadInt32()
		    this.AbilityBar_Shared_ServerInterruptCounter = int324

		    INSN_1820C0F6C:

		    if ( == 0)
                goto INSN_1820C0F9C
            endif

		    System.Single single5 = netBuffer.ReadFloat()

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.ForceSet(single5) //(Single value)
		    System.UInt16 _Identifier2 = modifiableFloat2._Identifier
		    this.AbilityBar_Shared_SpellCooldownModifier._Identifier = _Identifier2

		    INSN_1820C0F9C:

		    if ( == 0)
                goto INSN_1820C0FCC
            endif

		    System.Single single6 = netBuffer.ReadFloat()
		    single5 = single6

		    ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.ForceSet(single6) //(Single value)
		    System.UInt16 _Identifier3 = modifiableFloat3._Identifier
		    this.AbilityBar_Shared_TravelCooldownModifier._Identifier = _Identifier3

		    INSN_1820C0FCC:

		    if ( == 0)
                goto INSN_1820C0FFC
            endif

		    System.Single single7 = netBuffer.ReadFloat()
		    single5 = single7

		    ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.ForceSet(single7) //(Single value)
		    System.UInt16 _Identifier4 = modifiableFloat4._Identifier
		    this.AbilityBar_Shared_WeaponCooldownModifier._Identifier = _Identifier4

		    INSN_1820C0FFC:
		endif
        

		if ( == 0)
            goto INSN_1820C1104
        endif

		System.Int32 int325 = netBuffer.ReadInt32()

		[instruction error - managed method being called is null]

		.SetBufferLength()

		buffer_AbilityGroupSlotBuffer.Clear()

		if (int325 <= 0)
            goto INSN_1820C1104
        endif

		ProjectM.Network.NetworkId networkId4 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)

		[instruction error - managed method being called is null]

		.AddOrUpdateBufferWeakRef()
		ulong local140 = 0

		System.Boolean boolean18 = netBuffer.ReadBoolean()

		System.Int32 int326 = networkId4.Add(local140) //(T elem)
		local6 += 1

		INSN_1820C1104:

		if ( == 0)
            goto INSN_1820C1257
        endif

		System.Boolean boolean19 = netBuffer.ReadBoolean()

		System.Boolean boolean20 = netBuffer.ReadBoolean()

		System.Boolean boolean21 = netBuffer.ReadBoolean()

		System.Boolean boolean22 = netBuffer.ReadBoolean()

		System.Boolean boolean23 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1820C1163
        endif

		System.Int32 int327 = netBuffer.ReadInt32()
		this.Blood_BloodType = int327

		INSN_1820C1163:

		if (boolean20 == False)
            goto INSN_1820C1195
        endif

		System.Single single8 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat5 = ProjectM.ModifiableFloat.ForceSet(single8) //(Single value)
		System.UInt16 _Identifier5 = modifiableFloat5._Identifier
		this.Blood_MaxBlood._Identifier = _Identifier5

		INSN_1820C1195:

		if (boolean21 == False)
            goto INSN_1820C11E3
        endif
		ulong local160 = 0

		System.Single single9 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local160, 100, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Blood_Quality = single9

		INSN_1820C11E3:

		if (boolean22 == False)
            goto INSN_1820C1203
        endif

		System.Boolean boolean24 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.ForceSet(boolean24) //(Boolean value)
		this.Blood_ShowBloodHUD = modifiableBool2

		INSN_1820C1203:

		if ( == 0)
            goto INSN_1820C1257
        endif

		System.Single single10 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, -100, 1000, 2) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Blood_Value = single10

		INSN_1820C1257:

		if ( == 0)
            goto INSN_1820C1312
        endif

		System.Boolean boolean25 = netBuffer.ReadBoolean()
		boolean19 = boolean25

		System.Boolean boolean26 = netBuffer.ReadBoolean()
		boolean20 = boolean26

		System.Boolean boolean27 = netBuffer.ReadBoolean()
		boolean21 = boolean27

		if (boolean19 == False)
            goto INSN_1820C12BD
        endif

		System.Single single11 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat6 = ProjectM.ModifiableFloat.ForceSet(single11) //(Single value)
		System.UInt16 _Identifier6 = modifiableFloat6._Identifier
		this.CanFly_FlyingHeight._Identifier = _Identifier6

		INSN_1820C12BD:

		if (boolean20 == False)
            goto INSN_1820C12F2
        endif

		System.Single single12 = netBuffer.ReadFloat()
		single11 = single12

		ProjectM.ModifiableFloat modifiableFloat7 = ProjectM.ModifiableFloat.ForceSet(single12) //(Single value)
		System.UInt16 _Identifier7 = modifiableFloat7._Identifier
		this.CanFly_HeightAboveObstacle._Identifier = _Identifier7

		INSN_1820C12F2:

		if (boolean21 == False)
            goto INSN_1820C1312
        endif

		System.Boolean boolean28 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool3 = ProjectM.ModifiableBool.ForceSet(boolean28) //(Boolean value)
		this.CanFly_IsFlying = modifiableBool3

		INSN_1820C1312:

		if ( == 0)
            goto INSN_1820C134B
        endif

		System.Boolean boolean29 = netBuffer.ReadBoolean()
		boolean19 = boolean29

		System.Boolean boolean30 = netBuffer.ReadBoolean()
		this.CharacterVoiceActivity_IsSpeaking = boolean30

		if (boolean19 == False)
            goto INSN_1820C134B
        endif

		System.Int32 int328 = netBuffer.ReadInt32()
		this.CharacterVoiceActivity_VOIPUsername = int328

		INSN_1820C134B:

		if ( == 0)
            goto INSN_1820C1384
        endif

		System.Boolean boolean31 = netBuffer.ReadBoolean()
		boolean19 = boolean31

		System.Boolean boolean32 = netBuffer.ReadBoolean()
		this.CombatMusicListener_Shared_PlayOutro = boolean32

		if (boolean19 == False)
            goto INSN_1820C1384
        endif

		System.Int32 int329 = netBuffer.ReadInt32()
		this.CombatMusicListener_Shared_UnitPrefabGuid = int329

		INSN_1820C1384:

		if ( == 0)
            goto INSN_1820C14AB
        endif

		System.Boolean boolean33 = netBuffer.ReadBoolean()
		boolean19 = boolean33

		System.Boolean boolean34 = netBuffer.ReadBoolean()
		boolean20 = boolean34

		System.Boolean boolean35 = netBuffer.ReadBoolean()
		boolean21 = boolean35

		System.Boolean boolean36 = netBuffer.ReadBoolean()
		boolean22 = boolean36

		System.Boolean boolean37 = netBuffer.ReadBoolean()

		System.Boolean boolean38 = netBuffer.ReadBoolean()

		System.Boolean boolean39 = netBuffer.ReadBoolean()

		System.Boolean boolean40 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1820C140D
        endif

		System.Byte byte = netBuffer.ReadByte()
		this.CustomizationFeatures_AccessoriesIndex = byte

		INSN_1820C140D:

		if (boolean20 == False)
            goto INSN_1820C1423
        endif

		System.Byte byte2 = netBuffer.ReadByte()
		this.CustomizationFeatures_EyeColorIndex = byte2

		INSN_1820C1423:

		if (boolean21 == False)
            goto INSN_1820C1439
        endif

		System.Byte byte3 = netBuffer.ReadByte()
		this.CustomizationFeatures_FaceIndex = byte3

		INSN_1820C1439:

		if (boolean22 == False)
            goto INSN_1820C144F
        endif

		System.Byte byte4 = netBuffer.ReadByte()
		this.CustomizationFeatures_FeaturesIndex = byte4

		INSN_1820C144F:

		if ( == 0)
            goto INSN_1820C1466
        endif

		System.Byte byte5 = netBuffer.ReadByte()
		this.CustomizationFeatures_GenderIndex = byte5

		INSN_1820C1466:

		if ( == 0)
            goto INSN_1820C147D
        endif

		System.Byte byte6 = netBuffer.ReadByte()
		this.CustomizationFeatures_HairColorIndex = byte6

		INSN_1820C147D:

		if ( == 0)
            goto INSN_1820C1494
        endif

		System.Byte byte7 = netBuffer.ReadByte()
		this.CustomizationFeatures_HairStyleIndex = byte7

		INSN_1820C1494:

		if ( == 0)
            goto INSN_1820C14AB
        endif

		System.Byte byte8 = netBuffer.ReadByte()
		this.CustomizationFeatures_SkintoneIndex = byte8

		INSN_1820C14AB:

		if ( == 0)
            goto INSN_1820C14F8
        endif

		System.Boolean boolean41 = netBuffer.ReadBoolean()

		if (boolean41 == False)
            goto INSN_1820C14F8
        endif

		System.Single single13 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force = single13

		System.Single single14 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.y = single14

		System.Single single15 = netBuffer.ReadFloat()
		this.DeathRagdollForce_Force.z = single15

		INSN_1820C14F8:

		if ( == 0)
            goto INSN_1820C16E5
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

		System.Boolean boolean48 = netBuffer.ReadBoolean()

		System.Boolean boolean49 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1820C15A0
        endif

		System.Single single16 = netBuffer.ReadFloat()
		single11 = single16

		ProjectM.ModifiableFloat modifiableFloat8 = ProjectM.ModifiableFloat.ForceSet(single16) //(Single value)
		System.UInt16 _Identifier8 = modifiableFloat8._Identifier
		this.DynamicCollision_AgainstPlayers_HardnessThreshold._Identifier = _Identifier8

		INSN_1820C15A0:

		if (boolean20 == False)
            goto INSN_1820C15D5
        endif

		System.Single single17 = netBuffer.ReadFloat()
		single11 = single17

		ProjectM.ModifiableFloat modifiableFloat9 = ProjectM.ModifiableFloat.ForceSet(single17) //(Single value)
		System.UInt16 _Identifier9 = modifiableFloat9._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMax._Identifier = _Identifier9

		INSN_1820C15D5:

		if (boolean21 == False)
            goto INSN_1820C160A
        endif

		System.Single single18 = netBuffer.ReadFloat()
		single11 = single18

		ProjectM.ModifiableFloat modifiableFloat10 = ProjectM.ModifiableFloat.ForceSet(single18) //(Single value)
		System.UInt16 _Identifier10 = modifiableFloat10._Identifier
		this.DynamicCollision_AgainstPlayers_PushStrengthMin._Identifier = _Identifier10

		INSN_1820C160A:

		if (boolean22 == False)
            goto INSN_1820C163F
        endif

		System.Single single19 = netBuffer.ReadFloat()
		single11 = single19

		ProjectM.ModifiableFloat modifiableFloat11 = ProjectM.ModifiableFloat.ForceSet(single19) //(Single value)
		System.UInt16 _Identifier11 = modifiableFloat11._Identifier
		this.DynamicCollision_AgainstUnits_HardnessThreshold._Identifier = _Identifier11

		INSN_1820C163F:

		if ( == 0)
            goto INSN_1820C1675
        endif

		System.Single single20 = netBuffer.ReadFloat()
		single11 = single20

		ProjectM.ModifiableFloat modifiableFloat12 = ProjectM.ModifiableFloat.ForceSet(single20) //(Single value)
		System.UInt16 _Identifier12 = modifiableFloat12._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMax._Identifier = _Identifier12

		INSN_1820C1675:

		if ( == 0)
            goto INSN_1820C16AB
        endif

		System.Single single21 = netBuffer.ReadFloat()
		single11 = single21

		ProjectM.ModifiableFloat modifiableFloat13 = ProjectM.ModifiableFloat.ForceSet(single21) //(Single value)
		System.UInt16 _Identifier13 = modifiableFloat13._Identifier
		this.DynamicCollision_AgainstUnits_PushStrengthMin._Identifier = _Identifier13

		INSN_1820C16AB:

		if ( == 0)
            goto INSN_1820C16C4
        endif

		System.Single single22 = netBuffer.ReadFloat()
		this.DynamicCollision_AgainstUnits_RadiusVariation = single22

		INSN_1820C16C4:

		if ( == 0)
            goto INSN_1820C16E5
        endif

		System.Boolean boolean50 = netBuffer.ReadBoolean()

		ProjectM.ModifiableBool modifiableBool4 = ProjectM.ModifiableBool.ForceSet(boolean50) //(Boolean value)
		this.DynamicCollision_IsActive = modifiableBool4

		INSN_1820C16E5:

		if ( == 0)
            goto INSN_1820C1811
        endif

		System.Boolean boolean51 = netBuffer.ReadBoolean()
		boolean19 = boolean51

		System.Boolean boolean52 = netBuffer.ReadBoolean()
		boolean20 = boolean52

		System.Boolean boolean53 = netBuffer.ReadBoolean()
		boolean21 = boolean53

		System.Boolean boolean54 = netBuffer.ReadBoolean()
		boolean22 = boolean54

		if (boolean19 == False)
            goto INSN_1820C1759
        endif

		System.Single single23 = netBuffer.ReadFloat()
		single11 = single23

		ProjectM.ModifiableFloat modifiableFloat14 = ProjectM.ModifiableFloat.ForceSet(single23) //(Single value)
		System.UInt16 _Identifier14 = modifiableFloat14._Identifier
		this.Energy_GainPerSecond._Identifier = _Identifier14

		INSN_1820C1759:

		if (boolean20 == False)
            goto INSN_1820C178E
        endif

		System.Single single24 = netBuffer.ReadFloat()
		single11 = single24

		ProjectM.ModifiableFloat modifiableFloat15 = ProjectM.ModifiableFloat.ForceSet(single24) //(Single value)
		System.UInt16 _Identifier15 = modifiableFloat15._Identifier
		this.Energy_MaxEnergy._Identifier = _Identifier15

		INSN_1820C178E:

		if (boolean21 == False)
            goto INSN_1820C17C3
        endif

		System.Single single25 = netBuffer.ReadFloat()
		single11 = single25

		ProjectM.ModifiableFloat modifiableFloat16 = ProjectM.ModifiableFloat.ForceSet(single25) //(Single value)
		System.UInt16 _Identifier16 = modifiableFloat16._Identifier
		this.Energy_RegainEnergyChance._Identifier = _Identifier16

		INSN_1820C17C3:

		if (boolean22 == False)
            goto INSN_1820C1811
        endif
		ulong local316 = 0

		System.Single single26 = ProjectM.Network.NetworkSync.ReadRangedFloat(netBuffer, local316, 200, 3) //(NetBufferIn& netBuffer, Single min, Single max, Int32 decimals)
		this.Energy_Value = single26

		INSN_1820C1811:

		if ( == 0)
            goto INSN_1820C1E9E
        endif

		System.Boolean boolean55 = netBuffer.ReadBoolean()
		boolean19 = boolean55

		System.Boolean boolean56 = netBuffer.ReadBoolean()
		boolean22 = boolean56

		System.Boolean boolean57 = netBuffer.ReadBoolean()
		boolean20 = boolean57

		System.Boolean boolean58 = netBuffer.ReadBoolean()

		System.Boolean boolean59 = netBuffer.ReadBoolean()

		System.Boolean boolean60 = netBuffer.ReadBoolean()

		System.Boolean boolean61 = netBuffer.ReadBoolean()

		System.Boolean boolean62 = netBuffer.ReadBoolean()

		System.Boolean boolean63 = netBuffer.ReadBoolean()

		System.Boolean boolean64 = netBuffer.ReadBoolean()

		System.Boolean boolean65 = netBuffer.ReadBoolean()

		System.Boolean boolean66 = netBuffer.ReadBoolean()

		System.Boolean boolean67 = netBuffer.ReadBoolean()

		System.Boolean boolean68 = netBuffer.ReadBoolean()

		System.Boolean boolean69 = netBuffer.ReadBoolean()

		System.Boolean boolean70 = netBuffer.ReadBoolean()

		System.Boolean boolean71 = netBuffer.ReadBoolean()

		System.Boolean boolean72 = netBuffer.ReadBoolean()

		System.Boolean boolean73 = netBuffer.ReadBoolean()

		System.Boolean boolean74 = netBuffer.ReadBoolean()

		System.Boolean boolean75 = netBuffer.ReadBoolean()

		System.Boolean boolean76 = netBuffer.ReadBoolean()

		System.Boolean boolean77 = netBuffer.ReadBoolean()

		if (boolean19 == False)
            goto INSN_1820C19B5
        endif

		ProjectM.Network.NetworkId networkId5 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Equipment_ArmorChestSlotEntity = networkId5

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820C19B5:

		if (boolean22 == False)
            goto INSN_1820C19CF
        endif

		System.Int32 int3210 = netBuffer.ReadInt32()
		this.Equipment_ArmorChestSlotId = int3210

		INSN_1820C19CF:

		if (networkId5 == 0)
            goto INSN_1820C1A32
        endif

		ProjectM.Network.NetworkId networkId6 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Equipment_ArmorFootgearSlotEntity = networkId6

		[instruction error - managed method being called is null]
		ulong local376 = 0

		.AddOrUpdateComponentWeakRef()

		INSN_1820C1A32:
		ulong local377 = 0

		if ( == 0)
            goto INSN_1820C1A4C
        endif

		System.Int32 int3211 = netBuffer.ReadInt32()
		this.Equipment_ArmorFootgearSlotId = int3211

		INSN_1820C1A4C:

		if ( == 0)
            goto INSN_1820C1AAB
        endif

		ProjectM.Network.NetworkId networkId7 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Equipment_ArmorGlovesSlotEntity = networkId7

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820C1AAB:

		if ( == 0)
            goto INSN_1820C1AC2
        endif

		System.Int32 int3212 = netBuffer.ReadInt32()
		this.Equipment_ArmorGlovesSlotId = int3212

		INSN_1820C1AC2:

		if ( == 0)
            goto INSN_1820C1B21
        endif

		ProjectM.Network.NetworkId networkId8 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Equipment_ArmorHeadgearSlotEntity = networkId8

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820C1B21:

		if ( == 0)
            goto INSN_1820C1B38
        endif

		System.Int32 int3213 = netBuffer.ReadInt32()
		this.Equipment_ArmorHeadgearSlotId = int3213

		INSN_1820C1B38:

		if ( == 0)
            goto INSN_1820C1B97
        endif

		ProjectM.Network.NetworkId networkId9 = ProjectM.Network.NetworkSync.ReadNetworkId(netBuffer) //(NetBufferIn& netBuffer)
		this.Equipment_ArmorLegsSlotEntity = networkId9

		[instruction error - managed method being called is null]

		.AddOrUpdateComponentWeakRef()

		INSN_1820C1B97:

		if ( == 0)
            goto INSN_1820C1BAE
        endif

		System.Int32 int3214 = netBuffer.ReadInt32()
		this.Equipment_ArmorLegsSlotId = int3214

		INSN_1820C1BAE:

		if ( == 0)
            goto INSN_1820C1BE4
        endif

		System.Single single27 = netBuffer.ReadFloat()

		ProjectM.ModifiableFloat modifiableFloat17 = ProjectM.ModifiableFloat.ForceSet(single27) //(Single value)
		System.UInt16 _Identifier17 = modifiableFloat17._Identifier
		this.Equipment_ArmorLevel._Identifier = _Identifier17

		INSN_1820C1BE4:


