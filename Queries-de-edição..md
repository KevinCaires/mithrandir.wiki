Mutation que edita as EPI's do sistena:
```
mutation{
  updatePersonalProtectiveEquipment(input:{
    id:"Some id",
    name:"Some name",
    equipmentModel:"Some model",
    description:"Some description"
  }){
    personalProtectiveEquipment{
      id
      name
      equipmentModel
      serialNumber
      description
    }
  }
}
```

Mutation que edita os Equipamentos do sistema:
```
mutation{
  updateJobEquipment(input:{
    id:"Some id",
    name:"Some name",
    description:"Some description",
    equipmentModel:"Some model",
    serialNumber:"Some serial number"
  }){
    jobEquipment{
      id
      name
      description
      serialNumber
    }
  }
}
```

Mutation que edita o grupo de atividades:
```
mutation{
  updateJobGroup(input:{
    id:"Some id"
    description:"Some description"
  }){
    jobGroup{
      id
      name
      description
    }
  }
}
```

Mutation que edita a atividade:
```
mutation{
  updateJob(input:{
    id:"Some id",
    perMeter:false 'or' true
    valuePerMeter:Some float
    jobGroupId:"Some job group id"
    jobEquipmentId:"Some job equipment id"
    hasPpe:false 'or' true
    ppeId:"Some personal protective equipment"
  }){
    job{
      id
      name
      perMeter
      valuePerMeter
      jobGroup{
        id
        name
        description
      }
      hasPpe
      ppe{
        id
        name
        equipmentModel
        serialNumber
        description
      }
      jobEquipment{
        id
        name
        equipmentModel
        serialNumber
        description
      }
    }
  }
}
```

Mutation que edita a ordem de serviço:
```
mutation{
  updateServiceOrder(input:{
    id:"Some id"
    title:"Some title"
    description:"Some description"
    jobId:"Some job id"
    serviceValue: Some float value 
  }){
    serviceOrder{
      id
      title
      description
      serviceValue
      perMeter
      jobId{
        id
        name
        perMeter
        valuePerMeter
        jobGroup{
          id
          name
          description
        }
        hasPpe
        ppe{
          id
          name
          equipmentModel
          serialNumber
          description
        }
        jobEquipment{
          id
          name
          equipmentModel
          serialNumber
          description
        }
      }
    }
  }
}
```
