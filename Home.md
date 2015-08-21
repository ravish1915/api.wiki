Serialization:

def show 
 list = TodoList.find(params[:id})
 render json:list.as_json(:include::todo-items)
end

Example Associations in Rest Api

user =user.find(1)
user.as_json(include:{posts:{
                         include:{comments:{only:body}
                         },only:title}}).
