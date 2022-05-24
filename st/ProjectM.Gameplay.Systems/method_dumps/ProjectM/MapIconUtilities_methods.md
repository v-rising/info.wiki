Type: MapIconUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.MapIconUtilities
	static System.Boolean IsTeamAllowed(ProjectM.Team& team, ProjectM.Team& userTeam, ProjectM.TeamChecker& teamChecker, ProjectM.TeamBoundMapIcon& teamBoundMapIcon)

		if (constant1 == 1)
		      = userTeam.
		      = team.

		    System.Boolean isAllies = teamChecker.IsAllies()

		    if (isAllies == False)
                goto INSN_1810ACE35
            endif
		endif
        

		if (constant8 != 2)
            goto INSN_1810ACE39
        endif
		  = userTeam.
		  = team.

		System.Boolean isEnemies = teamChecker.IsEnemies()

		if (isEnemies != False)
            goto INSN_1810ACE39
        endif

		INSN_1810ACE35:

		INSN_1810ACE39:
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.MapIconUtilities
	static System.Boolean IsDiscoverable(Unity.Transforms.Translation& mapIconTranslation, Unity.Transforms.Translation& userTranslation, ProjectM.MapIconData& mapIconData)
		  = mapIconTranslation.
		  = userTranslation.

		if (mapIconData.RequiresReveal != False)
		    System.Single revealDistance = mapIconData.RevealDistance

		    if ( > revealDistance)
		        ulong local4 = 0
		        return local4
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.MapIconUtilities
	System.Void .ctor()

		base..ctor()
		return


