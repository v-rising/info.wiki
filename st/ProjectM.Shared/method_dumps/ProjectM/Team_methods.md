Type: Team


	Generated Pseudocode:

	Declaring Type: ProjectM.Team
	System.Void .ctor(Unity.Entities.Entity value)

		[instruction error - managed method being called is null]

		ProjectM.ModifiableNetworkedEntity modifiableNetworkedEntity = ProjectM.ModifiableNetworkedEntity.ForceSet()
		System.UInt16 _Identifier = modifiableNetworkedEntity._Identifier
		this.Value = constant12
		this. = _Identifier

		[instruction error - managed method being called is null]
		  = modifiableNetworkedEntity.
		this. = modifiableNetworkedEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Team
	System.Boolean Equals(ProjectM.Team other)
		  = this.

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		  = other.

		Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		System.Boolean boolean = Unity.Entities.Entity.op_Equality(syncedEntityOrNull, syncedEntityOrNull2) //(Entity lhs, Entity rhs)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Team
	System.Boolean Equals(System.Object obj)
		  = this.

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Team>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Team
	System.Int32 GetHashCode()
		  = this.

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		return syncedEntityOrNull



	Generated Pseudocode:

	Declaring Type: ProjectM.Team
	System.String ToString()
		  = this.

		System.Boolean boolean = .TryGetSyncedEntity()

		if (boolean == False)
		    return "(Entity not yet synced)"
		endif
        

		System.String string = System.String.Format("({0}:{1})", local5, local6) //(String format, Object arg0, Object arg1)
		return string


