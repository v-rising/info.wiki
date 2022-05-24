Type: ECBSyncPointManager


	Generated Pseudocode:

	Declaring Type: ProjectM.ECBSyncPointManager
	ProjectM.ECBSyncPointId get_CurrentSyncPoint()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ECBSyncPointManager
	System.Void set_CurrentSyncPoint(ProjectM.ECBSyncPointId value)
		this.<CurrentSyncPoint>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ECBSyncPointManager
	System.Void TriggerFrameSyncPoint(Unity.Entities.ComponentSystemBase cause)
		ProjectM.ECBSyncPointId CurrentSyncPoint = this.<CurrentSyncPoint>k__BackingField
		 += 1

		Unity.Entities.SystemTypeId systemId = Unity.Entities.UnsafeWorldUtility.GetSystemId(cause) //(ComponentSystemBase system)
		this.<CurrentSyncPoint>k__BackingField = CurrentSyncPoint
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ECBSyncPointManager
	System.Void TriggerHardSyncPoint(Unity.Entities.ComponentSystemBase cause)
		ProjectM.ECBSyncPointId CurrentSyncPoint = this.<CurrentSyncPoint>k__BackingField
		 += 1

		Unity.Entities.SystemTypeId systemId = Unity.Entities.UnsafeWorldUtility.GetSystemId(cause) //(ComponentSystemBase system)
		this.<CurrentSyncPoint>k__BackingField = CurrentSyncPoint
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ECBSyncPointManager
	System.Void OnCreate()
		ProjectM.ECBSyncPointId CurrentSyncPoint = this.<CurrentSyncPoint>k__BackingField
		 += 1

		Unity.Entities.SystemTypeId systemId = Unity.Entities.UnsafeWorldUtility.GetSystemId(this) //(ComponentSystemBase system)
		this.<CurrentSyncPoint>k__BackingField = CurrentSyncPoint
		systemId += 1

		Unity.Entities.SystemTypeId systemId2 = Unity.Entities.UnsafeWorldUtility.GetSystemId(this) //(ComponentSystemBase system)
		this.<CurrentSyncPoint>k__BackingField = CurrentSyncPoint
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ECBSyncPointManager
	System.Void OnUpdate()
		ProjectM.ECBSyncPointId CurrentSyncPoint = this.<CurrentSyncPoint>k__BackingField
		 += 1

		Unity.Entities.SystemTypeId systemId = Unity.Entities.UnsafeWorldUtility.GetSystemId(this) //(ComponentSystemBase system)
		this.<CurrentSyncPoint>k__BackingField = CurrentSyncPoint
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ECBSyncPointManager
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ECBSyncPointManager
	System.Void OnCreateForCompiler()

		base..ctor()
		return


