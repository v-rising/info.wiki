Type: ServerGameBalanceSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	static System.Void SerializeBase(ProjectM.ServerGameBalanceSettings& settings, Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0
		System.Int32 4 = 4

		netBuffer.Write()

		if (local2 < )

		    if (local2 == )

		        ProjectM.VBloodUnitSetting/StructData item = .Item

		        ProjectM.VBloodUnitSetting/StructData.Serialize(item, netBuffer) //(StructData& settings, NetBufferOut& netBuffer)
		        local2 += 1

		        if (local2 != )
                    goto INSN_182EE4310
                endif
		    endif
            

		    ProjectM.CastleStatModifiers.Serialize()
		    System.Byte dayEndHour = settings.GameTime.DayEndHour

		    ProjectM.GameTimeModifiers/StructData.Serialize()

		    ProjectM.UnitStatModifiers/StructData.Serialize()

		    ProjectM.UnitStatModifiers/StructData.Serialize()

		    ProjectM.VampireStatModifiers/StructData.Serialize()

		    ProjectM.EquipmentStatModifiers/StructData.Serialize()
		    Unity.Mathematics.half inventoryStacksModifier = settings.InventoryStacksModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, inventoryStacksModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half dropTableModifier_General = settings.DropTableModifier_General

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, dropTableModifier_General) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half dropTableModifier_Missions = settings.DropTableModifier_Missions

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, dropTableModifier_Missions) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half materialYieldModifier_Global = settings.MaterialYieldModifier_Global

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, materialYieldModifier_Global) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half bloodEssenceYieldModifier = settings.BloodEssenceYieldModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, bloodEssenceYieldModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half pvPVampireRespawnModifier = settings.PvPVampireRespawnModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, pvPVampireRespawnModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half journalVBloodSourceUnitMaxDistance = settings.JournalVBloodSourceUnitMaxDistance

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, journalVBloodSourceUnitMaxDistance) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half castleDecayRateModifier = settings.CastleDecayRateModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, castleDecayRateModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half castleBloodEssenceDrainModifier = settings.CastleBloodEssenceDrainModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, castleBloodEssenceDrainModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half castleSiegeTimer = settings.CastleSiegeTimer

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, castleSiegeTimer) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half castleUnderAttackTimer = settings.CastleUnderAttackTimer

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, castleUnderAttackTimer) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half buildCostModifier = settings.BuildCostModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, buildCostModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half recipeCostModifier = settings.RecipeCostModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, recipeCostModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half researchCostModifier = settings.ResearchCostModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, researchCostModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half refinementCostModifier = settings.RefinementCostModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, refinementCostModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half researchTimeModifier = settings.ResearchTimeModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, researchTimeModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half dismantleResourceModifier = settings.DismantleResourceModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, dismantleResourceModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half repairCostModifier = settings.RepairCostModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, repairCostModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half death_DurabilityFactorLoss = settings.Death_DurabilityFactorLoss

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, death_DurabilityFactorLoss) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half death_DurabilityLossFactorAsResources = settings.Death_DurabilityLossFactorAsResources

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, death_DurabilityLossFactorAsResources) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half bloodDrainModifier = settings.BloodDrainModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, bloodDrainModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half durabilityDrainModifier = settings.DurabilityDrainModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, durabilityDrainModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half garlicAreaStrengthModifier = settings.GarlicAreaStrengthModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, garlicAreaStrengthModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half holyAreaStrengthModifier = settings.HolyAreaStrengthModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, holyAreaStrengthModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half silverStrengthModifier = settings.SilverStrengthModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, silverStrengthModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half sunDamageModifier = settings.SunDamageModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, sunDamageModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half craftRateModifier = settings.CraftRateModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, craftRateModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half refinementRateModifier = settings.RefinementRateModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, refinementRateModifier) //(NetBufferOut& netBuffer, half half)
		    Unity.Mathematics.half servantConvertRateModifier = settings.ServantConvertRateModifier

		    ProjectM.Network.NetworkSync.WriteHalf(netBuffer, servantConvertRateModifier) //(NetBufferOut& netBuffer, half half)

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()

		    netBuffer.Write()
		    ProjectM.PlayerInteractionSettings/StructData playerInteractionSettings = settings.PlayerInteractionSettings
		    ProjectM.StartEndTimeData/StructData vSCastleWeekendTime = settings.PlayerInteractionSettings.VSCastleWeekendTime

		    ProjectM.PlayerInteractionSettings/StructData.Serialize(playerInteractionSettings, netBuffer) //(StructData settings, NetBufferOut& netBuffer)
		    System.Byte castleMinimumDistanceInFloors = settings.CastleMinimumDistanceInFloors

		    netBuffer.Write(castleMinimumDistanceInFloors) //(Byte source)
		    System.Byte clanSize = settings.ClanSize

		    netBuffer.Write(clanSize) //(Byte source)
		    System.Boolean bloodBoundEquipment = settings.BloodBoundEquipment

		    netBuffer.Write(bloodBoundEquipment) //(Boolean value)
		    System.Boolean teleportBoundItems = settings.TeleportBoundItems

		    netBuffer.Write(teleportBoundItems) //(Boolean value)
		    System.Boolean allWaypointsUnlocked = settings.AllWaypointsUnlocked

		    netBuffer.Write(allWaypointsUnlocked) //(Boolean value)
		    System.Boolean allowGlobalChat = settings.AllowGlobalChat

		    netBuffer.Write(allowGlobalChat) //(Boolean value)
		    System.Boolean canLootEnemyContainers = settings.CanLootEnemyContainers

		    netBuffer.Write(canLootEnemyContainers) //(Boolean value)
		    System.Boolean freeCastleClaim = settings.FreeCastleClaim

		    netBuffer.Write(freeCastleClaim) //(Boolean value)
		    System.Boolean freeCastleDestroy = settings.FreeCastleDestroy

		    netBuffer.Write(freeCastleDestroy) //(Boolean value)
		    System.Boolean announceSiegeWeaponSpawn = settings.AnnounceSiegeWeaponSpawn

		    netBuffer.Write(announceSiegeWeaponSpawn) //(Boolean value)
		    System.Boolean showSiegeWeaponMapIcon = settings.ShowSiegeWeaponMapIcon

		    netBuffer.Write(showSiegeWeaponMapIcon) //(Boolean value)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	static System.Void SerializeAdditional(ProjectM.ServerGameBalanceSettings& settings, Stunlock.Network.NetBufferOut& netBuffer)
		ulong local2 = 0

		netBuffer.Write()
		ulong local5 = 0
		System.Int32 4 = 4

		if (local5 < )

		    if (local5 == )

		        System.Int32 item = .Item

		        netBuffer.Write(item) //(Int32 source)
		        local5 += 1

		        if (local5 != )
                    goto INSN_182EE3FA0
                endif
		    endif
            
		      = settings.
		    Unity.Collections.FixedListInt64 unlockedResearch = settings.UnlockedResearch
		    System.Byte byte0014 = settings.UnlockedResearch.buffer.offset0016.byte0014
		    System.Byte byte00142 = settings.UnlockedResearch.buffer.offset0032.byte0014

		    netBuffer.Write()
		      = settings.
		    Unity.Collections.FixedListInt64 unlockedResearch2 = settings.UnlockedResearch
		    System.Byte byte00143 = settings.UnlockedResearch.buffer.offset0016.byte0014
		    System.Byte byte00144 = settings.UnlockedResearch.buffer.offset0032.byte0014

		    if (local5 >= constant5)
                goto INSN_182EE40DE
            endif
		      = settings.
		    System.Byte byte00145 = settings.UnlockedResearch.buffer.offset0016.byte0014
		    System.Byte byte00146 = settings.UnlockedResearch.buffer.offset0032.byte0014

		    System.Int32 item2 = .Item

		    netBuffer.Write(item2) //(Int32 source)
		    Unity.Collections.FixedListInt64 unlockedResearch3 = settings.UnlockedResearch
		    local5 += 1
		      = settings.
		    System.Byte byte00147 = settings.UnlockedResearch.buffer.offset0016.byte0014
		    System.Byte byte00148 = settings.UnlockedResearch.buffer.offset0032.byte0014

		    INSN_182EE40DE:
		    System.Int32 starterEquipmentId = settings.StarterEquipmentId

		    netBuffer.Write(starterEquipmentId) //(Int32 source)
		    System.Int32 starterResourcesId = settings.StarterResourcesId

		    netBuffer.Write(starterResourcesId) //(Int32 source)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	static System.Void Serialize(ProjectM.ServerGameBalanceSettings& settings, Stunlock.Network.NetBufferOut& netBuffer, ProjectM.ServerGameBalanceSettings/SerializeType serializeType)
		System.Int32 local3 = serializeType.value__

		netBuffer.Write()

		if (local3 == 0)
		    ulong local5 = 0

		    if (local3 == 0)

		        netBuffer.Write()
		        ulong local7 = 0
		        System.Int32 4 = 4

		        if (local3 != 0)
                    goto INSN_182EE48C0
                endif

		        if (local7 >= )
                    goto INSN_182EE4A20
                endif

		        if (local7 != )
                    goto INSN_182EE4930
                endif

		        System.Int32 item = .Item

		        netBuffer.Write(item) //(Int32 source)
		        local7 += 1

		        if (local7 != )
                    goto INSN_182EE49C0
                endif

		        INSN_182EE4A20:
		          = settings.
		        Unity.Collections.FixedListInt64 unlockedResearch = settings.UnlockedResearch
		        System.Byte byte0014 = settings.UnlockedResearch.buffer.offset0016.byte0014
		        System.Byte byte00142 = settings.UnlockedResearch.buffer.offset0032.byte0014

		        netBuffer.Write()
		          = settings.
		        Unity.Collections.FixedListInt64 unlockedResearch2 = settings.UnlockedResearch
		        System.Byte byte00143 = settings.UnlockedResearch.buffer.offset0016.byte0014
		        System.Byte byte00144 = settings.UnlockedResearch.buffer.offset0032.byte0014

		        if (local7 >= constant15)
                    goto INSN_182EE4B01
                endif
		          = settings.
		        System.Byte byte00145 = settings.UnlockedResearch.buffer.offset0016.byte0014
		        System.Byte byte00146 = settings.UnlockedResearch.buffer.offset0032.byte0014

		        System.Int32 item2 = .Item

		        netBuffer.Write(item2) //(Int32 source)
		        Unity.Collections.FixedListInt64 unlockedResearch3 = settings.UnlockedResearch
		        local7 += 1
		          = settings.
		        System.Byte byte00147 = settings.UnlockedResearch.buffer.offset0016.byte0014
		        System.Byte byte00148 = settings.UnlockedResearch.buffer.offset0032.byte0014

		        INSN_182EE4B01:
		        System.Int32 starterEquipmentId = settings.StarterEquipmentId

		        netBuffer.Write(starterEquipmentId) //(Int32 source)
		        System.Int32 starterResourcesId = settings.StarterResourcesId

		        netBuffer.Write(starterResourcesId) //(Int32 source)
		    endif
            

		    ProjectM.ServerGameBalanceSettings.SerializeBase(settings, netBuffer) //(ServerGameBalanceSettings& settings, NetBufferOut& netBuffer)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	static System.Void DeserializeBase(ProjectM.ServerGameBalanceSettings& output, Stunlock.Network.NetBufferIn& netBuffer)
		ulong local3 = 0

		System.Byte local4 = netBuffer.ReadByte()
		ulong local5 = 0
		System.Int64 local6 = 512

		if (local4 != constant8)
		    ulong local7 = 0

		    ProjectM.VBloodUnitSetting/StructData local8 = ProjectM.VBloodUnitSetting/StructData.Deserialize(netBuffer) //(NetBufferIn& netBuffer)

		    .Add()

		    if (local4 == constant8)
		    endif
            
		    ulong local9 = 0

		    ProjectM.CastleStatModifiers local10 = ProjectM.CastleStatModifiers.Deserialize()
		    System.Int64 local11 = 2



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	static System.Void DeserializeAdditional(ProjectM.ServerGameBalanceSettings& output, Stunlock.Network.NetBufferIn& netBuffer)
		ulong local2 = 0

		if (constant4 == 1)

		    System.Byte byte = netBuffer.ReadByte()

		    if (byte != constant7)

		        ProjectM.VBloodUnitSetting/StructData structData = ProjectM.VBloodUnitSetting/StructData.Deserialize(netBuffer) //(NetBufferIn& netBuffer)

		        .Add()

		        if (byte == constant7)
		        endif
                

		        System.Byte byte2 = netBuffer.ReadByte()

		        if (byte2 == constant12)
                    goto INSN_182EE34C8
                endif

		        System.Int32 int32 = netBuffer.ReadInt32()

		        .Add(int32) //(Int32& item)

		        if (byte2 != constant12)
                    goto INSN_182EE34A0
                endif

		        INSN_182EE34C8:

		        System.Int32 int322 = netBuffer.ReadInt32()
		        ulong local18 = 0
		        output.UnlockedResearch = local18
		        output. = local18
		        output. = local18
		        output.UnlockedResearch.buffer.offset0016.byte0006 = local18
		        output.UnlockedResearch.buffer.offset0016.byte0014 = local18
		        output.UnlockedResearch.buffer.offset0032.byte0006 = local18
		        output.UnlockedResearch.buffer.offset0032.byte0014 = local18
		        output.UnlockedResearch.buffer.byte0054 = local18

		        if (int322 <= 0)
                    goto INSN_182EE3525
                endif

		        System.Int32 int323 = netBuffer.ReadInt32()

		        .Add(int323) //(Int32& item)

		        if (int322 != 0)
                    goto INSN_182EE3500
                endif

		        INSN_182EE3525:

		        System.Int32 int324 = netBuffer.ReadInt32()
		        output.StarterEquipmentId = int324

		        System.Int32 int325 = netBuffer.ReadInt32()
		        output.StarterResourcesId = int325
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	static ProjectM.ServerGameBalanceSettings Deserialize(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.ServerGameBalanceSettings/SerializeType serializeType)

		[instruction error - managed method being called is null]

		if (il2cppMethodInfo == 0)

		    if (constant6 == 1)

		        System.Byte byte = serializeType.ReadByte()

		        if (byte != constant9)
		            ulong local10 = 0

		            ProjectM.VBloodUnitSetting/StructData structData = ProjectM.VBloodUnitSetting/StructData.Deserialize()

		            .Add(local10) //(T& item)

		            if (byte == constant9)
		            endif
                    

		            System.Byte byte2 = serializeType.ReadByte()

		            if (byte2 == constant12)
                        goto INSN_182EE3BC0
                    endif
		            ulong local16 = 0

		            [instruction error - managed method being called is null]

		            serializeType.Add(local16) //(Int32& item)

		            if (byte2 != constant12)
                        goto INSN_182EE3B94
                    endif

		            INSN_182EE3BC0:

		            [instruction error - managed method being called is null]
		            ulong local19 = 0

		            if (byte2 <= constant13)
                        goto INSN_182EE3C2A
                    endif
		            ulong local20 = 0

		            [instruction error - managed method being called is null]

		            .Add(local20) //(Int32& item)

		            if (byte2 != constant13)
                        goto INSN_182EE3C00
                    endif

		            INSN_182EE3C2A:

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]
		        endif
                

		        ProjectM.ServerGameBalanceSettings.DeserializeBase()
		        return netBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	System.String ToString()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		Unity.Mathematics.half inventoryStacksModifier = this.InventoryStacksModifier

		System.String string = System.String.Format("{0}: {1}", "InventoryStacksModifier", stringBuilder) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)
		Unity.Mathematics.half dropTableModifier_General = this.DropTableModifier_General

		System.String string2 = System.String.Format("{0}: {1}", "DropTableModifier_General", dropTableModifier_General) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string2) //(String value)
		Unity.Mathematics.half dropTableModifier_Missions = this.DropTableModifier_Missions

		System.String string3 = System.String.Format("{0}: {1}", "DropTableModifier_Missions", dropTableModifier_Missions) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string3) //(String value)
		Unity.Mathematics.half materialYieldModifier_Global = this.MaterialYieldModifier_Global

		System.String string4 = System.String.Format("{0}: {1}", "MaterialYieldModifier_Global", materialYieldModifier_Global) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string4) //(String value)

		.AppendToString(stringBuilder, "UnitModifiers_Global") //(StringBuilder stringBuilder, String prefix)

		.AppendToString(stringBuilder, "VampireModifiers") //(StringBuilder stringBuilder, String prefix)

		.AppendToString(stringBuilder, "EquipmentModifiers_Global") //(StringBuilder stringBuilder, String prefix)

		System.String string5 = stringBuilder.ToString()
		return string5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	static ProjectM.ServerGameBalanceSettings Get(SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> serverGameBalanceSettings)

		System.Boolean boolean = il2cppMethodInfo.HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		else
		endif
        
		return serverGameBalanceSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	System.Boolean IsHardCore()

		if (this.BloodBoundEquipment == False)
		    return True
		endif
        
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	System.Boolean IsVampirePvPEnabled()

		if (this.GameModeType == constant1)

		    if (this.PlayerDamageMode != constant2)

		        System.Boolean isVSPlayerActive = .IsVSPlayerActive()
		        return isVSPlayerActive
		    endif
            
		    System.Int64 local3 = 1
		    return local3
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameBalanceSettings
	System.Boolean IsCastlePvPEnabled()
		ProjectM.CastleDamageMode castleDamageMode = this.CastleDamageMode

		if (castleDamageMode != constant1)

		    if (castleDamageMode != constant2)

		        System.Boolean isVSCastleActive = .IsVSCastleActive()
		        return isVSCastleActive
		    endif
            
		    System.Int64 local4 = 1
		    return local4
		endif
        
		ulong local5 = 0
		return local5


