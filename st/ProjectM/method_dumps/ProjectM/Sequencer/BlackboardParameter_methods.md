Type: BlackboardParameter


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BlackboardParameter
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BlackboardParameter
	System.Void .ctor(System.String name, Stunlock.Sequencer.BlackboardRegisterType type, System.Boolean edit)
		System.Int32 local4 = type.value__
		ulong local5 = 0

		base..ctor()
		this.Name = name
		this.Type = local4

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		this.Guid = string
		this.Edit = edit
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BlackboardParameter
	System.Void .ctor(System.String name, Stunlock.Sequencer.BlackboardRegisterType type, ProjectM.Sequencer.BlackboardParameterCategory category, System.Boolean edit)
		System.Int32 local5 = category.value__
		System.Int32 local6 = type.value__
		ulong local7 = 0

		base..ctor()
		this.Name = name
		this.Type = local6
		this.Category = local5

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		this.Guid = string
		this.Edit = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BlackboardParameter
	System.Void .ctor(System.String name, Stunlock.Sequencer.BlackboardRegisterType type, ProjectM.Sequencer.BlackboardParameterCategory category, Stunlock.Sequencer.SocketDefaultValue defaultValue)
		System.Int32 local5 = category.value__
		System.Int32 local6 = type.value__
		ulong local7 = 0

		base..ctor()
		this.Name = name
		this.Type = local6
		this.Category = local5
		this.DefaultValue = 

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		this.Guid = string
		this.Edit = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BlackboardParameter
	System.Void .ctor(ProjectM.Sequencer.BlackboardParameter parameter)
		ulong local2 = 0

		base..ctor()
		System.String name = parameter.Name
		this.Name = name
		Stunlock.Sequencer.BlackboardRegisterType type = parameter.Type
		this.Type = type
		ProjectM.Sequencer.BlackboardParameterCategory category = parameter.Category
		this.Category = category
		Stunlock.Sequencer.SocketDefaultValue defaultValue = parameter.DefaultValue
		this.DefaultValue = defaultValue

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		this.Guid = string
		this.Edit = False
		return
		throw new System.NullReferenceException()


