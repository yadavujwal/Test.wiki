fig, ax = plt.subplots(figsize=(12, 8))
productivity_data.set_index('Assignee')[['Total_Story_Points', 'Committed_Story_Points']].plot(kind='bar', stacked=True, ax=ax, color=['skyblue', 'lightgreen'])
plt.title('Productivity by Assignee (Story Points)')
plt.xlabel('Assignee')
plt.ylabel('Story Points')
plt.xticks(rotation=45)
plt.legend(['Total Story Points', 'Committed Story Points'])
plt.tight_layout()

# Plot the data using a box plot to identify top and lower performers
fig, ax = plt.subplots(figsize=(12, 8))
sns.boxplot(x='Assignee', y='Story Points', data=df, ax=ax)
plt.title('Distribution of Story Points by Assignee')
plt.xlabel('Assignee')
plt.ylabel('Story Points')
plt.xticks(rotation=45)
plt.tight_layout()

plt.show()