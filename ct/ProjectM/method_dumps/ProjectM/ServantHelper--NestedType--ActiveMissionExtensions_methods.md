Type: ActiveMissionExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantHelper/ActiveMissionExtensions
	static System.Boolean ContainsServant(ProjectM.ActiveServantMission& activeMission, ProjectM.NetworkedEntity entity)

		Unity.Entities.Entity syncedEntityOrNull = entity.GetSyncedEntityOrNull()
		ulong local4 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Equality(syncedEntityOrNull, syncedEntityOrNull) //(Entity lhs, Entity rhs)

		if (boolean == False)

		    System.Boolean boolean2 = ProjectM.ServantHelper/ActiveMissionExtensions.ContainsServant(activeMission, syncedEntityOrNull) //(ActiveServantMission& activeMission, Entity servant)
		    return boolean2
		endif
        
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantHelper/ActiveMissionExtensions
	static System.Boolean ContainsServant(ProjectM.ActiveServantMission& activeMission, Unity.Entities.Entity servant)

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		System.Boolean boolean = Unity.Entities.Entity.op_Equality(syncedEntityOrNull, servant) //(Entity lhs, Entity rhs)

		if (boolean == False)

		    Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		    System.Boolean boolean2 = Unity.Entities.Entity.op_Equality(syncedEntityOrNull2, servant) //(Entity lhs, Entity rhs)

		    if (boolean2 == False)

		        Unity.Entities.Entity syncedEntityOrNull3 = .GetSyncedEntityOrNull()

		        System.Boolean boolean3 = Unity.Entities.Entity.op_Equality(syncedEntityOrNull3, servant) //(Entity lhs, Entity rhs)
		        return boolean3
		    endif
            
		    System.Int64 local14 = 1
		    return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantHelper/ActiveMissionExtensions
	static System.Void GetValidServants(ProjectM.ActiveServantMission& activeMission, Unity.Collections.NativeList`1<Unity.Entities.Entity> result)

		result.Clear()
		Unity.Entities.Entity _Entity = activeMission.Servant1._Entity
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( != 0)

		    result.Add()
		endif
        
		Unity.Entities.Entity _Entity2 = activeMission.Servant2._Entity
		ulong local6 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)
            goto INSN_181BEA628
        endif

		result.Add()

		INSN_181BEA628:
		Unity.Entities.Entity _Entity3 = activeMission.Servant3._Entity
		ulong local9 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Inequality(_Entity3, _Entity2) //(Entity lhs, Entity rhs)

		if (boolean == False)
            goto INSN_181BEA65E
        endif

		result.Add()

		INSN_181BEA65E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantHelper/ActiveMissionExtensions
	static System.Double GetCompletionTime(ProjectM.ActiveServantMission& activeMission, ProjectM.ServantMissionSettingsSingleton& settings)
		System.Single missionLength = activeMission.MissionLength
		return missionLength


