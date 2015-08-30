The recipe system reduction context has an extant feature which allows reporting quality assurance documents of arbitrary schemas via `rc.report_qametric(..)`. Of course, for a single kit it's best to adopt a coherent schema, and the events reported by the infrastructure itself of course follow a particular schema.

Firstly, all qa metric reports will have a `_recipe_system` subdocument added that describes the environment (minimally) at the time of the qa_metric:

    _recipe_system:
        datasets: [list of]
            filename: [filename]
            types: [types]
        prim_name: [prim_name