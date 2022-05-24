Type: Faction


	Generated Pseudocode:

	Declaring Type: ProjectM.Faction
	System.Boolean IsFriendlyTowards(ProjectM.Faction& faction)

		ProjectM.FactionBlobAsset value = this.Value
		ProjectM.FactionEnum friendly = value.Friendly

		ProjectM.FactionBlobAsset value2 = .Value
		System.Boolean local6 = value2.Membership > friendly
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Faction
	System.Boolean IsNeutralTowards(ProjectM.Faction& faction)

		ProjectM.FactionBlobAsset value = this.Value
		ProjectM.FactionEnum neutral = value.Neutral

		ProjectM.FactionBlobAsset value2 = .Value
		System.Boolean local6 = value2.Membership > neutral
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Faction
	System.Boolean IsHostileTowards(ProjectM.Faction& faction)

		ProjectM.FactionBlobAsset value = this.Value
		ProjectM.FactionEnum hostile = value.Hostile

		ProjectM.FactionBlobAsset value2 = .Value
		System.Boolean local6 = value2.Membership > hostile
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Faction
	System.Boolean HasRelationTowards(ProjectM.FactionRelation relation, ProjectM.Faction& faction)

		ProjectM.FactionEnum relation = this.GetRelation(relation) //(FactionRelation relation)
		System.Int32 local5 = relation.value__

		ProjectM.FactionBlobAsset value = .Value
		System.Boolean local8 = value.Membership > local5
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Faction
	System.Boolean HasRelationTowards(ProjectM.FactionEnum relation, ProjectM.Faction& faction)
		System.Int32 local3 = relation.value__

		ProjectM.FactionBlobAsset value = .Value
		System.Boolean local6 = value.Membership > local3
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Faction
	ProjectM.FactionEnum GetRelation(ProjectM.FactionRelation relation)

		if (il2cppMethodInfo != 0)

		    if (il2cppMethodInfo != 0)

		        if (il2cppMethodInfo == 1)

		            ProjectM.FactionBlobAsset value = this.Value
		            ProjectM.FactionEnum hostile = value.Hostile
		            return hostile
		        endif
                

		        ProjectM.FactionBlobAsset value2 = this.Value
		        ProjectM.FactionEnum neutral = value2.Neutral
		        return neutral
		    endif
            

		    ProjectM.FactionBlobAsset value3 = this.Value
		    ProjectM.FactionEnum friendly = value3.Friendly
		    return friendly
		endif
        

		System.String string = System.String.Format()
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string) //(String message)


