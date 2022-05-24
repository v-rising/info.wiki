Type: PrefabBoundFlag


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabBoundFlag
	System.Boolean GetValue(UnityEngine.Component ownerComponent)

		if (this.InheritToVariants == False)
		    ulong local3 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(ownerComponent, local3) //(Object x, Object y)

		    if (boolean == False)

		        UnityEngine.GameObject gameObject = ownerComponent.gameObject

		        ProjectM.PrefabGuidComponent componentInParent = ProjectM.GetComponentUtility.GetComponentInParent<ProjectM.PrefabGuidComponent>(gameObject) //(GameObject gameObject)
		        ulong local9 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(componentInParent, local9) //(Object x, Object y)

		        if (boolean2 == False)
		            System.String prefabGuid = this.PrefabGuid
		            System.String _Guid = componentInParent._Guid

		            System.Boolean boolean3 = System.String.Equals(_Guid, prefabGuid) //(String a, String b)

		            if (boolean3 != False)
                        goto INSN_184560ADB
                    endif
		        endif
                
		        ulong local15 = 0
		        return local15
		    endif
            
		    System.Boolean flag = this.Flag
		    return flag
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabBoundFlag
	System.Void .ctor()

		base..ctor()
		return


