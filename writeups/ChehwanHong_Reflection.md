**Project 3 – Individual Reflection**

Chehwan Hong

Our original specification focused on building a restaurant order management system using a singly linked FIFO queue and MVC. Most of our original design stayed the same, but order cancellation changed from a stretch goal to our main change feature in Deliverable 4. We prioritized completing and testing the core features rather than implementing every stretch goal.

In Week 10, I thought separation of concerns simply meant dividing a program into different classes. Now, I understand that each class should have a clear responsibility without depending on unnecessary information from other classes. For example, OrderView does not need to know how OrderQueue manages its nodes. This separation allowed me to develop and test the model independently while my teammate worked on the view and controller.

Adding the cancellation feature showed me the importance of designing for change. I had to carefully manage the head, tail, size, and connections between nodes while maintaining FIFO order. Our MVC structure allowed us to add this feature without redesigning the entire system. If I started over, I would include cancellation in the original system diagram and show how the controller communicates with the model when removing a specific order.

MVC sometimes felt like extra work because even a small feature required changes in multiple classes. However, we handled this by keeping each class focused on its own responsibility, which made debugging and testing easier.

My approach to using GenAI became more specific and focused throughout the project. In Deliverable 1, I mainly used ChatGPT to brainstorm features. In Deliverable 2, I used it to review our specification and test plan. During Deliverables 3 and 4, I focused more on troubleshooting, implementation, and solving specific problems. I learned that providing detailed context leads to more useful suggestions. I also learned the importance of reviewing AI-generated suggestions, making my own decisions, and verifying everything through testing in Eclipse.

Overall, this project helped me understand how good software design makes programs easier to maintain, test, and modify.
