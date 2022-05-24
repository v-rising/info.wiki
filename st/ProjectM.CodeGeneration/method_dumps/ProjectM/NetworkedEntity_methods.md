Type: NetworkedEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedEntity
	System.Void .ctor(System.Boolean waitingForSync, Unity.Entities.Entity entity)
		this._WaitingForSync = waitingForSync
		this._Entity = entity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedEntity
	static System.Boolean SyncStateEquals(ProjectM.NetworkedEntity& one, ProjectM.NetworkedEntity& two)

		if (constant2 != constant1)
		    ulong local2 = 0
		    return local2
		endif
        
		Unity.Entities.Entity _Entity = two._Entity
		Unity.Entities.Entity _Entity2 = one._Entity

		System.Boolean boolean = Unity.Entities.Entity.op_Equality(_Entity2, _Entity) //(Entity lhs, Entity rhs)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedEntity
	static ProjectM.NetworkedEntity ServerEntity(Unity.Entities.Entity entity)
		ulong local1 = 0
		entity.Index = local1
		entity.Version = il2cppMethodInfo
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedEntity
	static ProjectM.NetworkedEntity op_Implicit(Unity.Entities.Entity entity)
		ulong local1 = 0
		entity.Index = local1
		entity.Version = il2cppMethodInfo
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedEntity
	System.Boolean TryGetSyncedEntity(Unity.Entities.Entity& entity)
		Unity.Entities.Entity _Entity = this._Entity
		entity.Index = _Entity
		System.Boolean local3 = constant1 == 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedEntity
	Unity.Entities.Entity GetEntityOnServer()
		Unity.Entities.Entity _Entity = this._Entity
		return _Entity



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedEntity
	Unity.Entities.Entity GetSyncedEntityOrNull()

		if (constant1 != 0)
		    ulong local1 = 0

		    [instruction error - managed method being called is null]
		    return 
		endif
        
		Unity.Entities.Entity _Entity = this._Entity
		return _Entity



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedEntity
	System.Int32 GetHashCode()

		if (constant1 != 0)
		    ulong local1 = 0
		    return local1
		endif
        
		Unity.Entities.Entity _Entity = this._Entity
		return _Entity



	Generated Pseudocode:

	Declaring Type: ProjectM.NetworkedEntity
	static System.Void .cctor()


