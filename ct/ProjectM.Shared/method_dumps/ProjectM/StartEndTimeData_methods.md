Type: StartEndTimeData


	Generated Pseudocode:

	Declaring Type: ProjectM.StartEndTimeData
	ProjectM.StartEndTimeData/StructData Convert()
		System.Byte startHour = this.StartHour
		System.Byte startMinute = this.StartMinute
		System.Byte endHour = this.EndHour
		System.Byte endMinute = this.EndMinute
		return startHour



	Generated Pseudocode:

	Declaring Type: ProjectM.StartEndTimeData
	System.Void CopyTime(ProjectM.StartEndTimeData from)
		System.Byte startHour = from.StartHour
		this.StartHour = startHour
		System.Byte startMinute = from.StartMinute
		this.StartMinute = startMinute
		System.Byte endHour = from.EndHour
		this.EndHour = endHour
		System.Byte endMinute = from.EndMinute
		this.EndMinute = endMinute
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StartEndTimeData
	System.Object Clone()

		System.Object object = base.MemberwiseClone()
		return object



	Generated Pseudocode:

	Declaring Type: ProjectM.StartEndTimeData
	System.Void .ctor()

		base..ctor()
		return


