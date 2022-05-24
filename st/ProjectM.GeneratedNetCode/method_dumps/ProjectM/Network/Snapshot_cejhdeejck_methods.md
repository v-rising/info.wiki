Type: Snapshot_cejhdeejck


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cejhdeejck
	System.Void SerializeSnapshot(Stunlock.Network.NetBufferOut& netBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>& frameChanged, ProjectM.Network.SerializeEntityParams& data)
		ulong local4 = 0
		System.Int32 35 = 35
		System.Int32 1 = 1
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.SnapshotFrameChangedBuffer item = .Item
		System.Boolean local8 = item > data.LastAckedServerFrame

		[instruction error - managed method being called is null]
		local5 += 1
		ulong local11 = 0

		ProjectM.Network.NetworkSync.WriteBitsUpTo64(netBuffer, local4, local11, 1) //(NetBufferOut& netBuffer, NativeBitArray& bitArray, Int32 srcStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (item != 0)

		    netBuffer.Write()
		    System.Boolean syncedServerDebugSettings_AggroDisabled = this.SyncedServerDebugSettings_AggroDisabled

		    netBuffer.Write(syncedServerDebugSettings_AggroDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_AllProgressionUnlocked = this.SyncedServerDebugSettings_AllProgressionUnlocked

		    netBuffer.Write(syncedServerDebugSettings_AllProgressionUnlocked) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_AllWaypointsUnlocked = this.SyncedServerDebugSettings_AllWaypointsUnlocked

		    netBuffer.Write(syncedServerDebugSettings_AllWaypointsUnlocked) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_BloodDrainDisabled = this.SyncedServerDebugSettings_BloodDrainDisabled

		    netBuffer.Write(syncedServerDebugSettings_BloodDrainDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_BuildCostsDisabled = this.SyncedServerDebugSettings_BuildCostsDisabled

		    netBuffer.Write(syncedServerDebugSettings_BuildCostsDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_BuildingAreaRestrictionDisabled = this.SyncedServerDebugSettings_BuildingAreaRestrictionDisabled

		    netBuffer.Write(syncedServerDebugSettings_BuildingAreaRestrictionDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_BuildingEnableDebugging = this.SyncedServerDebugSettings_BuildingEnableDebugging

		    netBuffer.Write(syncedServerDebugSettings_BuildingEnableDebugging) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_BuildingFloorTerritoryDisabled = this.SyncedServerDebugSettings_BuildingFloorTerritoryDisabled

		    netBuffer.Write(syncedServerDebugSettings_BuildingFloorTerritoryDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_BuildingPlacementRestrictionsDisabled = this.SyncedServerDebugSettings_BuildingPlacementRestrictionsDisabled

		    netBuffer.Write(syncedServerDebugSettings_BuildingPlacementRestrictionsDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_BuildingReplacementDisabled = this.SyncedServerDebugSettings_BuildingReplacementDisabled

		    netBuffer.Write(syncedServerDebugSettings_BuildingReplacementDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_CastleHeartBloodEssenceDisabled = this.SyncedServerDebugSettings_CastleHeartBloodEssenceDisabled

		    netBuffer.Write(syncedServerDebugSettings_CastleHeartBloodEssenceDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_CastleLimitsDisabled = this.SyncedServerDebugSettings_CastleLimitsDisabled

		    netBuffer.Write(syncedServerDebugSettings_CastleLimitsDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_CooldownsDisabled = this.SyncedServerDebugSettings_CooldownsDisabled

		    netBuffer.Write(syncedServerDebugSettings_CooldownsDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_DayNightCycleDisabled = this.SyncedServerDebugSettings_DayNightCycleDisabled

		    netBuffer.Write(syncedServerDebugSettings_DayNightCycleDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_DisableDebugEvents = this.SyncedServerDebugSettings_DisableDebugEvents

		    netBuffer.Write(syncedServerDebugSettings_DisableDebugEvents) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_DropsDisabled = this.SyncedServerDebugSettings_DropsDisabled

		    netBuffer.Write(syncedServerDebugSettings_DropsDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_DurabilityDisabled = this.SyncedServerDebugSettings_DurabilityDisabled

		    netBuffer.Write(syncedServerDebugSettings_DurabilityDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_DynamicCloudsDisabled = this.SyncedServerDebugSettings_DynamicCloudsDisabled

		    netBuffer.Write(syncedServerDebugSettings_DynamicCloudsDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_DynamicCollisionDisabled = this.SyncedServerDebugSettings_DynamicCollisionDisabled

		    netBuffer.Write(syncedServerDebugSettings_DynamicCollisionDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_EveryoneIsAdmin = this.SyncedServerDebugSettings_EveryoneIsAdmin

		    netBuffer.Write(syncedServerDebugSettings_EveryoneIsAdmin) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_FeedWoundedRequirementDisabled = this.SyncedServerDebugSettings_FeedWoundedRequirementDisabled

		    netBuffer.Write(syncedServerDebugSettings_FeedWoundedRequirementDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_FreeBuildingPlacementEnabled = this.SyncedServerDebugSettings_FreeBuildingPlacementEnabled

		    netBuffer.Write(syncedServerDebugSettings_FreeBuildingPlacementEnabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_HighCastleRoofsEnabled = this.SyncedServerDebugSettings_HighCastleRoofsEnabled

		    netBuffer.Write(syncedServerDebugSettings_HighCastleRoofsEnabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_HitEffectsDisabled = this.SyncedServerDebugSettings_HitEffectsDisabled

		    netBuffer.Write(syncedServerDebugSettings_HitEffectsDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_LinnCastleRoofsEnabled = this.SyncedServerDebugSettings_LinnCastleRoofsEnabled

		    netBuffer.Write(syncedServerDebugSettings_LinnCastleRoofsEnabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_NPCsDisabled = this.SyncedServerDebugSettings_NPCsDisabled

		    netBuffer.Write(syncedServerDebugSettings_NPCsDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_PlayersInvulnerabilityEnabled = this.SyncedServerDebugSettings_PlayersInvulnerabilityEnabled

		    netBuffer.Write(syncedServerDebugSettings_PlayersInvulnerabilityEnabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_SunDamageDisabled = this.SyncedServerDebugSettings_SunDamageDisabled

		    netBuffer.Write(syncedServerDebugSettings_SunDamageDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_TileCollisionDisabled = this.SyncedServerDebugSettings_TileCollisionDisabled

		    netBuffer.Write(syncedServerDebugSettings_TileCollisionDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_TutorialPopupsDisabled = this.SyncedServerDebugSettings_TutorialPopupsDisabled

		    netBuffer.Write(syncedServerDebugSettings_TutorialPopupsDisabled) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_Use3DHeight = this.SyncedServerDebugSettings_Use3DHeight

		    netBuffer.Write(syncedServerDebugSettings_Use3DHeight) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_UseDeathSequencesInsteadOfRagdolls = this.SyncedServerDebugSettings_UseDeathSequencesInsteadOfRagdolls

		    netBuffer.Write(syncedServerDebugSettings_UseDeathSequencesInsteadOfRagdolls) //(Boolean value)
		    System.Boolean syncedServerDebugSettings_UseSunblockerChecksForFly = this.SyncedServerDebugSettings_UseSunblockerChecksForFly

		    netBuffer.Write(syncedServerDebugSettings_UseSunblockerChecksForFly) //(Boolean value)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.Snapshot_cejhdeejck
	System.Void DeserializeSnapshot(Stunlock.Network.NetBufferIn& netBuffer, ProjectM.Network.DeserializeEntityParams& data)
		ulong local3 = 0
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		ulong local5 = 0

		ProjectM.Network.NetworkSync.ReadBitsUpTo64(netBuffer, local3, local5, 1) //(NetBufferIn& netBuffer, NativeBitArray& bitArray, Int32 destStartIndex, Int32 bitCount)

		[instruction error - managed method being called is null]

		if (local3 != 0)

		    System.Boolean boolean = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_AdminOnlyDebugEvents = boolean

		    System.Boolean boolean2 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_AggroDisabled = boolean2

		    System.Boolean boolean3 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_AllProgressionUnlocked = boolean3

		    System.Boolean boolean4 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_AllWaypointsUnlocked = boolean4

		    System.Boolean boolean5 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_BloodDrainDisabled = boolean5

		    System.Boolean boolean6 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_BuildCostsDisabled = boolean6

		    System.Boolean boolean7 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_BuildingAreaRestrictionDisabled = boolean7

		    System.Boolean boolean8 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_BuildingEnableDebugging = boolean8

		    System.Boolean boolean9 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_BuildingFloorTerritoryDisabled = boolean9

		    System.Boolean boolean10 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_BuildingPlacementRestrictionsDisabled = boolean10

		    System.Boolean boolean11 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_BuildingReplacementDisabled = boolean11

		    System.Boolean boolean12 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_CastleHeartBloodEssenceDisabled = boolean12

		    System.Boolean boolean13 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_CastleLimitsDisabled = boolean13

		    System.Boolean boolean14 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_CooldownsDisabled = boolean14

		    System.Boolean boolean15 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_DayNightCycleDisabled = boolean15

		    System.Boolean boolean16 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_DisableDebugEvents = boolean16

		    System.Boolean boolean17 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_DropsDisabled = boolean17

		    System.Boolean boolean18 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_DurabilityDisabled = boolean18

		    System.Boolean boolean19 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_DynamicCloudsDisabled = boolean19

		    System.Boolean boolean20 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_DynamicCollisionDisabled = boolean20

		    System.Boolean boolean21 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_EveryoneIsAdmin = boolean21

		    System.Boolean boolean22 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_FeedWoundedRequirementDisabled = boolean22

		    System.Boolean boolean23 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_FreeBuildingPlacementEnabled = boolean23

		    System.Boolean boolean24 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_HighCastleRoofsEnabled = boolean24

		    System.Boolean boolean25 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_HitEffectsDisabled = boolean25

		    System.Boolean boolean26 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_LinnCastleRoofsEnabled = boolean26

		    System.Boolean boolean27 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_NPCsDisabled = boolean27

		    System.Boolean boolean28 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_PlayersInvulnerabilityEnabled = boolean28

		    System.Boolean boolean29 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_SunDamageDisabled = boolean29

		    System.Boolean boolean30 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_TileCollisionDisabled = boolean30

		    System.Boolean boolean31 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_TutorialPopupsDisabled = boolean31

		    System.Boolean boolean32 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_Use3DHeight = boolean32

		    System.Boolean boolean33 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_UseDeathSequencesInsteadOfRagdolls = boolean33

		    System.Boolean boolean34 = netBuffer.ReadBoolean()
		    this.SyncedServerDebugSettings_UseSunblockerChecksForFly = boolean34
		endif
        
		return


