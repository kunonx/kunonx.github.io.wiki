```C
#include <stdio.h>

typedef struct student
{
	char name[30];
	int math_score;
	int english_score;
}Student;

Student students[30] = {0,};

void output_data();
void create_data();

int main()
{
	int i;
	printf("== 성적 저장 프로그램 ==\n");
	while(1)
	{
		printf("메뉴를 선택하세요\n");
		printf("1. 입력\n");
		printf("2. 출력\n");
		printf("원하시는 번호를 입력하세요> ");
		scanf("%d", &i);
		switch(i)
		{
		case 1:
			create_data();
			break;
		case 2:
			output_data();
			break;
		}
	}
}

void output_data()
{
	int i;
	printf("몇 번째 학생의 정보를 가져오실 껀가요? ");
	scanf("%d", &i);
	if(students[i].name == NULL)
	{
		printf("해당 학생에 대한 정보가 없습니다!\n");
	}
	printf("이름: %s, 수학 점수: %d, 영어 점수: %d\n", students[i].name,
		students[i].math_score, students[i].english_score);
}

void create_data()
{
	int i;
	printf("몇 번째 학생의 정보를 저장하실 껀가요? ");
	scanf("%d", &i);
	printf("해당 학생의 이름을 입력하세요: ");
	scanf("%s", students[i].name);
	printf("수학 점수는? ");
	scanf("%d", &(students[i].math_score));
	printf("영어 점수는? ");
	scanf("%d", &(students[i].english_score));
	printf("%d번째 학생의 데이터가 저장됨", i);
}
```