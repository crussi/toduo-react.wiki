Project = Astro.Class({
    name: 'Project',
    collection: Projects,
    fields: {
        Title: {
            type:'string',
            validator:[
                Validators.minLength(3),
                Validators.maxLength(100)
            ]
        },
        Outcome: {
            type:'string',
            validator:[
                Validators.minLength(3),
                Validators.maxLength(100)
            ]
        },
        DateDue: {
            type:'date',
            optional: true
        },
        PctComplete: {
            type:'number',
            transient: true
        },
        IsComplete: {
            type:boolean,
            transient: true
        },
        dateCreated: {
            type: 'date',
            immutable: true
        },
        Tasks: {
            type:'array',
            default: function() {return [];}    
        }
    },
    methods: {
        load: function(data) {
            //Note: expects data from ProjectForm.jsx
            this.set({
                Title: data.Title,
                Outcome: data.Outcome,
                DateDue: data.DateDue
            });
        },
        addTask: function(task) {
             if (task && task.trim().length > 0) {
                this.push('Tasks',{"Task":task, "IsComplete":false});
            }           
        }
    },
    events: {
        afterInit: function() {
            var total = 0, complete = 0;
            for (var i = 0; i<= this.Tasks.length; i++){
                total++;
                complete = this.Tasks[i].IsComplete ? complete++ : complete;
            }
            this.set('PctComplete',complete/total);
            this.set('IsComplete',this.PctComplete == 1 ? true : false);
        }
    }
});
