Welcome to the LSTM-Force-Predictor wiki!


Abstract 
How can we predict future manipulation force sequences in order to plan safe robot trajectories?
 
In the UK alone, there are more than 30 automotive manufacturers building in excess of 70 models of vehicle. Together they produce Over 1.3 million cars and 78,000 commercial vehicles every year”. 
Although already highly automated, the manufacture of these vehicles all require humans to install long, flexible, objects such as wiring, seals and hoses, and manufactures have for a long time being looking for a way to automate this complex task.
The state of the art when it comes to installing such deformable linear objects or (DLOs) is to use humans.
To date, only humans have the dexterity and foresight to robustly handle DLOs in an industrial environment.
In this work, we propose a Long-Short-Term-Memory (LSTM) model capable of efficiently predicting manipulation forces over entire robot trajectories, even when the manipulated object is physically constrained by the workspace environment, given only the robot's planned or previous position data.
Results show that manipulation forces from bending and pulling DLOs can be efficiently modelled in only 40 minutes using an LSTM with only a modest amount of training data.
  
The goal of this work was to produce a robotic system capable of helping human workers in industry install physically complex parts that are long and flexible, such as electrical wiring, hoses and seals. 
These objects can be easily damaged when pulled around sharp chassis members and a robotic system will need to reason about how the DLO may become trapped or snagged when manipulated and what can be done to either prevent or remedy the snagging.  
This is particularly important when faced with multiple or variable obstacles or when the DLO itself is variable such as coiled in the opposite direction and thus does not behave as expected. 
 
Even humans can have problems with dynamic environments, but we are usually very good at resolving problems by leveraging on our previous experiences. 
By training a robotic agent with enough experience, could it solve unforeseen problems when manipulating complex objects?
What sort of data should we collect to train the robotic agent?
Can a deep understanding the system physics in regard to the interaction between object deformation and contact dynamics help us collect better data and select smarter features for training?  
 
The first contribution of this work is an investigation into the complex contact dynamics encountered when manipulating DLOs in and around sharp-edged obstacles, such as those found in vehicle chassis, leading to high levels of friction force that can easily damage delicate parts.
The investigation returned a novel physics model that accurately predicted bending and pulling forces for such manipulation tasks which was then validated by incorporating the model into a novel robot trajectory planner that successfully manipulated DLOs, manoeuvring them to areas of the task-space other controllers failed to reach. 
 
The second part of this contribution investigates whether it is possible to learn a model of the system dynamics using various types of machine learning to map robot states to the resulting manipulation force. 
This part, together with the knowledge gained from the physics investigation, highlighted some of the major limitations of using traditional machine learning methods to solve this kind of task.
 
The third part of this contribution, a culmination of the previously gained insights, is a novel recurrent neural network LSTM model, that uses sequential data from the robot's past routes through the task-space to predict future trajectory forces.
The model can make accurate force predictions for every time-step of an entire robot trajectory from start to finish using only the robot's joint angles or Cartesian positions as input. 
The network was trained by developing a new way of splitting the robot's long trajectories into GPU manageable chunks while maintaining correlation between chunks. This not only increased efficiency and accuracy as a result, but also enabled the model to make force predictions for any time-step along the trajectory despite the variable input size to the network. 

